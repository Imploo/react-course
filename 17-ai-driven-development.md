# 17 — AI-Driven Development met React

> Je doel is niet om React uit je hoofd te schrijven, maar om het te begrijpen zodat je AI effectief kunt instrueren. Dit hoofdstuk bevat concrete strategieën, prompt patronen en code review tips.

---

## De AI-First Workflow

```
1. JIJ begrijpt wat er nodig is (deze cursus!)
2. JIJ beschrijft het in een prompt
3. AI schrijft de code
4. JIJ reviewt en begrijpt de output
5. JIJ geeft feedback voor iteratie
```

### Waarom begrip essentieel is

Zonder begrip van React kun je:
- ❌ Niet beoordelen of de AI-output correct is
- ❌ Niet de juiste architecturale keuzes aangeven
- ❌ Niet debuggen als iets niet werkt
- ❌ Niet effectief itereren

Met begrip kun je:
- ✅ Specifieke, gerichte prompts schrijven
- ✅ Herkennen of Server/Client Components correct zijn
- ✅ Performance problemen spotten
- ✅ De AI sturen naar de juiste patterns

---

## Prompt Strategieën

### 1. Specificeer de Tech Stack

```
❌ Vaag:
"Maak een pagina die concerten toont"

✅ Specifiek:
"Maak een Next.js 16 App Router pagina op /concerts die:
- Een Server Component is die concerten ophaalt uit Prisma
- Tailwind CSS gebruikt voor styling
- Een Client Component ConcertFilter heeft voor filteren op venue
- Loading state met Suspense en een skeleton component
- Error handling met error.tsx"
```

### 2. Specificeer het Component Type

```
✅ "Maak een Server Component dat..."
✅ "Maak een Client Component ('use client') dat..."
✅ "Maak een Server Action in app/actions.ts dat..."
```

### 3. Refereer naar Specifieke APIs en Patterns

```
✅ "Gebruik useActionState voor het formulier met pending state"
✅ "Gebruik TanStack Query's useInfiniteQuery voor paginatie"
✅ "Gebruik Zustand voor de winkelwagen state met persist middleware"
✅ "Gebruik de 'use cache' directive met cacheLife('hours')"
```

### 4. Geef Architecturale Context

```
✅ "Dit project gebruikt:
- Next.js 16 met App Router
- Prisma als ORM
- TanStack Query voor client-side data
- Zustand voor client state
- Tailwind CSS + shadcn/ui
- De React Compiler (geen handmatige useMemo nodig)"
```

---

## Prompt Templates

### Nieuwe Pagina

```
Maak een Next.js pagina op /concerts/[id] die:
1. Een Server Component is
2. Concert data ophaalt via Prisma: db.concerts.findUnique({ where: { id } })
3. Metadata genereert (title, description)
4. Een Client Component <BookingButton> bevat voor het boeken
5. Reviews laadt in een Suspense boundary met skeleton
6. Error handling heeft via error.tsx
```

### Nieuw Formulier

```
Maak een formulier voor het aanmaken van een concert:
1. Server Action in app/actions/concerts.ts
2. Validatie met Zod (name: verplicht, date: geldige datum, venue: verplicht)
3. Client Component formulier met useActionState
4. Loading state in de submit button via useFormStatus
5. Error weergave onder het formulier
6. Na succes: revalidatePath('/concerts') en redirect
```

### Data Tabel

```
Maak een concerten-overzicht pagina:
1. Server Component die data ophaalt
2. Client Component DataTable met TanStack Table
3. Kolommen: naam, datum, locatie, prijs, acties
4. Sorteerbaar op alle kolommen
5. Filterbaar op locatie
6. Paginatie (10 per pagina)
7. Gebruik shadcn/ui Table components
```

### Feature Module

```
Maak een complete reviews feature:
1. Server Component: app/concerts/[id]/reviews/page.tsx
2. Data fetching: reviews ophalen bij concert ID
3. Server Action: createReview met Zod validatie
4. Client Component: ReviewForm met sterren-rating
5. Optimistic update met useOptimistic
6. TanStack Query invalidation na submit
```

---

## Code Review Checklist

Wanneer AI code voor je genereert, check deze punten:

### Component Type
- [ ] Zijn Server Components echt server-only? (geen useState/useEffect)
- [ ] Staat `'use client'` alleen waar nodig? (niet te hoog in de tree)
- [ ] Worden Server Actions correct gemarkeerd met `'use server'`?

### Data Flow
- [ ] Is er geen onnodige prop drilling? (gebruik Context of Zustand waar nodig)
- [ ] Worden zware berekeningen niet in de client gedaan als ze op de server kunnen?
- [ ] Zijn er geen N+1 query problemen? (check database calls in loops)

### Performance
- [ ] Worden grote lijsten correct gestreamed met Suspense?
- [ ] Zijn er geen onnodige re-renders? (check of `'use client'` boundary correct is)
- [ ] Worden afbeeldingen via `next/image` geladen?

### Security
- [ ] Valideren Server Actions hun input? (Zod of vergelijkbaar)
- [ ] Checken Server Actions de authenticatie?
- [ ] Lekken er geen secrets naar de client?

### Patterns
- [ ] Volgen formulieren het `useActionState` pattern?
- [ ] Gebruiken Client Components de juiste hooks?
- [ ] Is error handling aanwezig? (error.tsx, try/catch in actions)

---

## Veelgemaakte AI Fouten en Hoe Ze te Herkennen

### 1. Alles als Client Component

```tsx
// ❌ AI maakt soms alles 'use client'
'use client';

export default function ConcertsPage() {
  const [concerts, setConcerts] = useState([]);
  useEffect(() => {
    fetch('/api/concerts').then(r => r.json()).then(setConcerts);
  }, []);
  // ...
}
```

**Fix**: *"Maak dit een Server Component. Haal data op met await in de component body. Gebruik alleen 'use client' voor de interactieve filter."*

### 2. Verouderde Patterns

```tsx
// ❌ AI kan verouderde patterns genereren
import { useRouter } from 'next/router';  // Pages Router!
export const getServerSideProps = ...      // Pages Router!
```

**Fix**: *"Gebruik de Next.js App Router, niet de Pages Router. Gebruik 'next/navigation' voor useRouter."*

### 3. Onnodige useMemo/useCallback

```tsx
// ❌ Met React Compiler is dit overbodig
const memoized = useMemo(() => data.filter(x => x.active), [data]);
```

**Fix**: *"Dit project gebruikt de React Compiler. Verwijder onnodige useMemo en useCallback calls."*

### 4. Geen Error Handling

```tsx
// ❌ Geen validatie of error handling in Server Action
'use server';
export async function createConcert(formData: FormData) {
  await db.concerts.create({
    data: { name: formData.get('name') },  // Geen validatie!
  });
}
```

**Fix**: *"Voeg Zod validatie toe. Return een error object bij validatiefouten in plaats van te throwen. Voeg een try/catch toe voor database fouten."*

---

## CLAUDE.md Template voor React Projecten

Maak een `CLAUDE.md` in je project root zodat AI-tools je project kennen:

```markdown
# Project: [Naam]

## Tech Stack
- Next.js 16 (App Router)
- React 19 met React Compiler
- TypeScript (strict mode)
- Prisma ORM + PostgreSQL
- TanStack Query v5 voor client-side data
- Zustand voor client state
- Tailwind CSS + shadcn/ui
- Zod voor validatie

## Architectuur Regels
- Server Components zijn de standaard
- 'use client' alleen voor interactieve UI (zo diep mogelijk)
- Server Actions voor alle mutaties (geen API routes voor app-mutations)
- TanStack Query voor client-side data needs
- Zustand alleen voor echte client state (cart, UI preferences)

## Code Conventies
- Geen useMemo/useCallback (React Compiler is actief)
- Zod validatie in alle Server Actions
- Error handling: return { error: string } patroon, geen throws
- Formulieren: useActionState + useFormStatus pattern
- Styling: Tailwind utility classes + cn() helper

## Bestandsstructuur
- app/actions/ — Server Actions
- app/(routes)/ — Route groepen
- components/ui/ — shadcn/ui components
- components/ — App-specifieke components
- lib/ — Utilities en configuratie
- stores/ — Zustand stores
```

---

## Effectieve Iteratie

### Stap 1: Start breed

```
"Maak de basis structuur voor een concert booking app met Next.js 16.
Maak de volgende pagina's: /, /concerts, /concerts/[id], /cart, /checkout."
```

### Stap 2: Verfijn per feature

```
"Voeg aan de /concerts/[id] pagina toe:
- Een booking sectie met datumpicker en aantal tickets
- Een Server Action voor het toevoegen aan de winkelwagen
- Optimistic update op de cart icon in de header"
```

### Stap 3: Polish

```
"Voeg loading states toe met skeletons voor de concert detail pagina.
Voeg error boundaries toe. Optimaliseer de afbeeldingen met next/image."
```

---

## Samenvatting

| Principe | Uitleg |
|----------|--------|
| **Wees specifiek** | Noem exact welke API, hook of pattern je wilt |
| **Geef context** | Beschrijf je tech stack en conventies |
| **Review alles** | Check component types, data flow, security |
| **Itereer** | Begin breed, verfijn per feature |
| **Documenteer** | Gebruik CLAUDE.md voor project-brede instructies |

---

[← Vorige: React Compiler](./16-react-compiler.md) | [Volgende: Cheat Sheet →](./18-cheat-sheet.md)
