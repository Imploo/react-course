# 14 — Data Fetching & Caching in Next.js

> Angular heeft HttpClient met interceptors en RxJS operators voor caching. Next.js heeft een volledig ander model: Server Components voor fetching, en een gelaagd caching-systeem. Dit hoofdstuk legt uit hoe data stroomt.

---

## Data Fetching in Server Components

De eenvoudigste manier — gewoon `async/await`:

```tsx
// app/concerts/page.tsx (Server Component)
export default async function ConcertsPage() {
  // Optie 1: fetch API
  const res = await fetch('https://api.example.com/concerts');
  const concerts = await res.json();

  // Optie 2: Direct database
  const concerts = await db.concerts.findMany();

  // Optie 3: Elke async functie
  const concerts = await getConcerts();

  return <ConcertList concerts={concerts} />;
}
```

### Parallel Data Fetching

```tsx
export default async function ConcertPage({ params }: Props) {
  const { id } = await params;

  // ✅ Parallel — beide starten tegelijk
  const [concert, reviews] = await Promise.all([
    getConcert(id),
    getReviews(id),
  ]);

  return (
    <div>
      <h1>{concert.name}</h1>
      <ReviewList reviews={reviews} />
    </div>
  );
}
```

### Waterval Vermijden

```tsx
// ❌ WATERVAL: reviews wacht op concert
const concert = await getConcert(id);        // 200ms
const reviews = await getReviews(concert.id); // 300ms
// Totaal: 500ms

// ✅ PARALLEL: beide tegelijk
const concertPromise = getConcert(id);
const reviewsPromise = getReviews(id);
const [concert, reviews] = await Promise.all([concertPromise, reviewsPromise]);
// Totaal: 300ms
```

---

## Streaming met Suspense

Toon kritieke content meteen, stream minder belangrijke content later:

```tsx
import { Suspense } from 'react';

export default async function ConcertPage({ params }: Props) {
  const { id } = await params;
  const concert = await getConcert(id);  // Snel — await dit

  return (
    <div>
      {/* Meteen zichtbaar */}
      <h1>{concert.name}</h1>
      <p>{concert.venue}</p>

      {/* Streamt later met loading state */}
      <Suspense fallback={<ReviewsSkeleton />}>
        <Reviews concertId={id} />
      </Suspense>

      <Suspense fallback={<RecommendationsSkeleton />}>
        <Recommendations genre={concert.genre} />
      </Suspense>
    </div>
  );
}

// Async Server Component — wordt gestreamed
async function Reviews({ concertId }: { concertId: string }) {
  const reviews = await getReviews(concertId);  // Kan langzaam zijn
  return <ReviewList reviews={reviews} />;
}
```

---

## Caching Model (Next.js 15+)

**Belangrijke verandering**: Sinds Next.js 15 is **niets standaard gecached**. Je moet expliciet opt-in.

### fetch() Caching

```tsx
// Niet gecached (standaard)
const data = await fetch('https://api.example.com/data');

// Gecached (opt-in)
const data = await fetch('https://api.example.com/data', {
  cache: 'force-cache',
});

// Tijdsgebonden cache
const data = await fetch('https://api.example.com/data', {
  next: { revalidate: 3600 },  // 1 uur
});

// Met tags voor invalidatie
const data = await fetch('https://api.example.com/concerts', {
  next: { tags: ['concerts'] },
});
```

### Request Deduplicatie

Meerdere dezelfde fetch calls binnen één render worden automatisch gededupliceerd:

```tsx
// Beide components fetchen dezelfde URL — maar slechts 1 HTTP request
async function ConcertTitle({ id }: { id: string }) {
  const concert = await fetch(`/api/concerts/${id}`).then(r => r.json());
  return <h1>{concert.name}</h1>;
}

async function ConcertVenue({ id }: { id: string }) {
  const concert = await fetch(`/api/concerts/${id}`).then(r => r.json());
  return <p>{concert.venue}</p>;
}
```

Voor niet-fetch functies gebruik je `React.cache()`:

```tsx
import { cache } from 'react';

const getConcert = cache(async (id: string) => {
  return db.concerts.findUnique({ where: { id } });
});
```

---

## Cache Components & `use cache` (Next.js 16)

Dit is de nieuwste caching-benadering. Enable met `cacheComponents: true` in `next.config.ts`.

### Drie soorten content in één route

```tsx
import { Suspense } from 'react';
import { cookies } from 'next/headers';
import { cacheLife } from 'next/cache';

export default function DashboardPage() {
  return (
    <>
      {/* 1. STATISCH — automatisch in de static shell */}
      <header>
        <h1>Dashboard</h1>
        <nav>...</nav>
      </header>

      {/* 2. GECACHED — dynamische data, maar gecached */}
      <CachedStats />

      {/* 3. DYNAMISCH — streamt bij elke request */}
      <Suspense fallback={<p>Laden...</p>}>
        <PersonalizedContent />
      </Suspense>
    </>
  );
}

// Gecachede component met 'use cache'
async function CachedStats() {
  'use cache';
  cacheLife('hours');  // Geldig voor uren

  const stats = await db.stats.getOverview();
  return <StatsGrid data={stats} />;
}

// Dynamische component — leest cookies, moet per request
async function PersonalizedContent() {
  const session = (await cookies()).get('session');
  const recs = await getRecommendations(session?.value);
  return <RecommendationList items={recs} />;
}
```

### `cacheLife` profielen

```tsx
'use cache';
cacheLife('seconds');   // Korte cache
cacheLife('minutes');   // Enkele minuten
cacheLife('hours');     // Uren
cacheLife('days');      // Dagen
cacheLife('weeks');     // Weken
cacheLife('max');       // Zo lang mogelijk

// Of custom:
cacheLife({
  stale: 3600,      // 1 uur tot "stale"
  revalidate: 7200,  // 2 uur tot hervalidatie
  expire: 86400,     // 1 dag tot verwijdering
});
```

### `cacheTag` voor invalidatie

```tsx
import { cacheTag, revalidateTag } from 'next/cache';

async function ConcertList() {
  'use cache';
  cacheTag('concerts');  // Tag voor gerichte invalidatie
  cacheLife('hours');

  const concerts = await db.concerts.findMany();
  return <ul>{concerts.map(c => <li key={c.id}>{c.name}</li>)}</ul>;
}

// In een Server Action:
export async function createConcert(formData: FormData) {
  'use server';
  await db.concerts.create({ ... });
  revalidateTag('concerts');  // Invalideert alle 'concerts' cache entries
}
```

---

## Geavanceerde APIs

### `unstable_after`: Code na Response

Voer code uit nadat de response klaar is met streamen — handig voor logging, analytics, of cache warming:

```tsx
import { unstable_after as after } from 'next/server';

export default async function Page() {
  const data = await fetchData();

  after(async () => {
    // Dit draait NADAT de response is verstuurd
    await logPageView('/concerts');
    await warmCache('related-concerts');
  });

  return <div>{data.title}</div>;
}
```

### `cacheSignal`: Cache Lifecycle

In Server Components kun je `cacheSignal` gebruiken als cleanup/abort signal voor `React.cache()` lifetimes:

```tsx
import { cache } from 'react';

const getData = cache(async (signal) => {
  const res = await fetch('/api/data', { signal });
  return res.json();
});
```

Dit geeft je controle over wanneer gecachede berekeningen worden afgebroken.

---

## Data Fetching in Client Components

### Optie 1: Promise doorgeven van Server naar Client

```tsx
// Server Component
export default function Page() {
  const concertsPromise = getConcerts();  // Start fetch, NIET awaiten

  return (
    <Suspense fallback={<Loading />}>
      <ConcertFilter concertsPromise={concertsPromise} />
    </Suspense>
  );
}

// Client Component
'use client';
import { use } from 'react';

function ConcertFilter({ concertsPromise }: { concertsPromise: Promise<Concert[]> }) {
  const concerts = use(concertsPromise);  // Resolvet de promise
  const [filter, setFilter] = useState('');
  // ...
}
```

### Optie 2: TanStack Query (voor complexe client-side data needs)

```tsx
'use client';

function ConcertSearch() {
  const [query, setQuery] = useState('');

  const { data, isPending } = useQuery({
    queryKey: ['concerts', 'search', query],
    queryFn: () => searchConcerts(query),
    enabled: query.length > 2,
  });

  return (
    <div>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      {isPending && <p>Zoeken...</p>}
      {data?.map(c => <ConcertCard key={c.id} concert={c} />)}
    </div>
  );
}
```

---

## Caching Strategie: Beslisboom

```
Is de data gebruiker-specifiek?
├── Ja → Suspense + streaming (cookies/headers)
└── Nee → Verandert het vaak?
    ├── Ja (elke seconde) → Suspense + streaming
    ├── Soms (minuten/uren) → 'use cache' + cacheLife
    └── Zelden (dagen/weken) → 'use cache' + cacheLife('max')
```

---

## Angular Vergelijking

| Angular (Signals) | Next.js |
|------------------|---------|
| `resource()` / `rxResource()` | Server Component `await fetch()` |
| `resource().value()` | Gewone variabele na `await` |
| `resource().isLoading()` | `<Suspense>` boundary / `loading.tsx` |
| Signal-based cache in service | `'use cache'` directive / `cacheLife()` |
| `resource().reload()` | `revalidatePath()` / `revalidateTag()` |
| Dependent resource (signal als request) | Sequentiële `await` in Server Components |
| `Promise.all()` in service | `Promise.all()` |
| `@defer` voor lazy loading | `<Suspense>` boundary |

---

## Samenvatting

| Methode | Waar | Wanneer |
|---------|------|---------|
| `await` in Server Component | Server | Standaard data fetching |
| `Promise.all()` | Server | Parallel fetching |
| `<Suspense>` | Server/Client | Streaming langzame data |
| `fetch({ cache: 'force-cache' })` | Server | Expliciet cachen van fetch |
| `'use cache'` + `cacheLife()` | Server | Component/functie level caching |
| `cacheTag()` + `revalidateTag()` | Server | Gerichte cache invalidatie |
| `use(promise)` | Client | Promise resolven met Suspense |
| TanStack Query | Client | Complexe client-side data needs |

> **AI Tip**: *"Gebruik Server Components voor alle data fetching. Gebruik Promise.all voor parallel requests. Wrap langzame queries in Suspense met skeleton loading states. Gebruik 'use cache' met cacheLife('hours') voor data die niet real-time hoeft te zijn."*

---

[← Vorige: Server Actions](./13-server-actions.md) | [Volgende: State Management →](./15-state-management.md)
