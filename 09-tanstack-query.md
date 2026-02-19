# 09 — TanStack Query (React Query)

> Als Angular developer ken je `resource()` en `HttpClient` voor data fetching. TanStack Query is het React-equivalent — maar dan met ingebouwde caching, deduplicatie, en state management. Dit is een van de belangrijkste libraries in het React ecosysteem.

---

## Waarom TanStack Query?

React heeft geen ingebouwde HTTP client. Je kunt `fetch` + `useEffect` gebruiken, maar dan moet je zelf regelen:
- Loading states
- Error handling
- Caching
- Deduplicatie
- Refetching
- Stale data
- Optimistic updates

TanStack Query regelt dit allemaal.

### Angular vergelijking

| Angular (modern) | TanStack Query |
|-----------------|---------------|
| `resource()` / `rxResource()` | `useQuery()` |
| `HttpClient.post()` | `useMutation()` |
| `resource().value()` | `data` (returned waarde) |
| `resource().isLoading()` | `isPending` / `isFetching` |
| `resource().error()` | `isError` / `error` |
| Service met signal cache | Query cache (automatisch) |
| `computed()` derived data | Selector op query data |

---

## Setup

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,  // 5 minuten "vers"
      gcTime: 30 * 60 * 1000,    // 30 minuten in cache
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
    </QueryClientProvider>
  );
}
```

---

## Queries: Data Ophalen

### Basis query

```tsx
import { useQuery } from '@tanstack/react-query';

function ConcertList() {
  const { data, isPending, isError, error, isFetching } = useQuery({
    queryKey: ['concerts'],              // Unieke cache key
    queryFn: async () => {               // De fetch functie
      const res = await fetch('/api/concerts');
      if (!res.ok) throw new Error('Fout bij ophalen');
      return res.json() as Promise<Concert[]>;
    },
  });

  if (isPending) return <p>Laden...</p>;
  if (isError) return <p>Fout: {error.message}</p>;

  return (
    <ul>
      {data.map(concert => (
        <li key={concert.id}>{concert.name}</li>
      ))}
    </ul>
  );
}
```

### Met parameters

```tsx
function ConcertDetail({ concertId }: { concertId: string }) {
  const { data: concert } = useQuery({
    queryKey: ['concerts', concertId],      // Key bevat de parameter
    queryFn: () => fetchConcert(concertId), // Functie gebruikt dezelfde parameter
  });

  // ...
}
```

### Angular equivalent

```typescript
// Angular met resource() — signal-based data fetching
@Component({
  template: `
    @if (concertResource.value(); as concert) {
      <h1>{{ concert.name }}</h1>
    } @else if (concertResource.isLoading()) {
      <p>Laden...</p>
    }
  `
})
export class ConcertDetailComponent {
  private route = inject(ActivatedRoute);
  private http = inject(HttpClient);

  concertId = toSignal(this.route.params.pipe(map(p => p['id'])));

  concertResource = rxResource({
    request: () => this.concertId(),
    loader: ({ request: id }) =>
      this.http.get<Concert>(`/api/concerts/${id}`),
  });
}
```

**Vergelijking**: Angular's `resource()` is vergelijkbaar met `useQuery` — beide bieden loading/error states en reageren op parameterwijzigingen. Het verschil is dat TanStack Query standaard caching, deduplicatie en background refetching biedt.

---

## Query Keys: Het Cache Systeem

Query keys zijn arrays die de cache-entry uniek identificeren. Ze werken hiërarchisch:

```tsx
// Basis
useQuery({ queryKey: ['concerts'] });

// Met parameter
useQuery({ queryKey: ['concerts', concertId] });

// Met filters
useQuery({ queryKey: ['concerts', { status: 'upcoming', page: 1 }] });

// Hiërarchische invalidatie
queryClient.invalidateQueries({ queryKey: ['concerts'] });
// ↑ Invalideert ALLE queries die beginnen met 'concerts':
//   ['concerts'], ['concerts', '123'], ['concerts', { status: 'upcoming' }]
```

**Best practice**: Maak query key factories:

```tsx
const concertKeys = {
  all: ['concerts'] as const,
  lists: () => [...concertKeys.all, 'list'] as const,
  list: (filters: Filters) => [...concertKeys.lists(), filters] as const,
  details: () => [...concertKeys.all, 'detail'] as const,
  detail: (id: string) => [...concertKeys.details(), id] as const,
};

// Gebruik
useQuery({ queryKey: concertKeys.detail(concertId), queryFn: ... });
queryClient.invalidateQueries({ queryKey: concertKeys.lists() });
```

---

## State Lifecycle

```
Nieuw query          → status: 'pending', fetchStatus: 'fetching'
Data ontvangen       → status: 'success', fetchStatus: 'idle'
staleTime verstreken → data is 'stale'
Component mount      → Als stale: background refetch (fetchStatus: 'fetching')
                       Je ziet METEEN de gecachede data + background update
Window focus         → Als stale: background refetch
Fout                 → status: 'error', retry 3x automatisch
```

### isPending vs isFetching

```
isPending:  Geen data beschikbaar (eerste keer laden)
isFetching: Er wordt gefetcht (ook als er al data is uit cache)

isPending && isFetching → Eerste keer laden, geen cache
!isPending && isFetching → Data uit cache wordt ververst op de achtergrond
```

---

## Mutations: Data Wijzigen

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';

function CreateConcertForm() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (newConcert: CreateConcertDTO) => {
      const res = await fetch('/api/concerts', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(newConcert),
      });
      if (!res.ok) throw new Error('Fout bij aanmaken');
      return res.json() as Promise<Concert>;
    },
    onSuccess: () => {
      // Invalideer de concerts lijst → triggert refetch
      queryClient.invalidateQueries({ queryKey: ['concerts'] });
    },
  });

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    mutation.mutate({
      name: formData.get('name') as string,
      venue: formData.get('venue') as string,
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" required />
      <input name="venue" required />
      <button disabled={mutation.isPending}>
        {mutation.isPending ? 'Opslaan...' : 'Aanmaken'}
      </button>
      {mutation.isError && <p>Fout: {mutation.error.message}</p>}
    </form>
  );
}
```

### Angular equivalent

```typescript
// Angular: mutatie in een service met signals
@Injectable({ providedIn: 'root' })
export class ConcertService {
  private http = inject(HttpClient);
  private concertsList = signal<Concert[]>([]);

  createConcert(data: CreateConcertDTO) {
    this.http.post<Concert>('/api/concerts', data).subscribe(newConcert => {
      this.concertsList.update(list => [...list, newConcert]);
    });
  }
}
```

**Verschil**: In Angular moet je zelf de cache updaten (signal.update). TanStack Query's `invalidateQueries` triggert automatisch een refetch.

---

## Optimistic Updates

Toon de verwachte staat meteen, draai terug bij fouten:

```tsx
const mutation = useMutation({
  mutationFn: (updatedConcert: Concert) =>
    fetch(`/api/concerts/${updatedConcert.id}`, {
      method: 'PUT',
      body: JSON.stringify(updatedConcert),
    }),

  onMutate: async (updatedConcert) => {
    // 1. Cancel lopende queries
    await queryClient.cancelQueries({ queryKey: ['concerts', updatedConcert.id] });

    // 2. Bewaar vorige data (voor rollback)
    const previousConcert = queryClient.getQueryData(['concerts', updatedConcert.id]);

    // 3. Optimistisch updaten
    queryClient.setQueryData(['concerts', updatedConcert.id], updatedConcert);

    return { previousConcert };  // Context voor rollback
  },

  onError: (err, updatedConcert, context) => {
    // 4. Rollback bij fout
    queryClient.setQueryData(
      ['concerts', updatedConcert.id],
      context?.previousConcert
    );
  },

  onSettled: () => {
    // 5. Altijd refetchen voor de zekerheid
    queryClient.invalidateQueries({ queryKey: ['concerts'] });
  },
});
```

---

## Dependent Queries

Query B wacht op het resultaat van Query A:

```tsx
function UserOrders({ userId }: { userId: string }) {
  // Query A: Haal user op
  const { data: user } = useQuery({
    queryKey: ['users', userId],
    queryFn: () => fetchUser(userId),
  });

  // Query B: Haal orders op — alleen als user beschikbaar is
  const { data: orders } = useQuery({
    queryKey: ['orders', user?.id],
    queryFn: () => fetchOrders(user!.id),
    enabled: !!user?.id,  // Draait pas als user er is
  });

  // ...
}
```

**Angular parallel**: Dit is vergelijkbaar met een `resource()` die een andere signal als `request` gebruikt — de resource herlaadt automatisch als de input signal verandert.

---

## Infinite Queries (Paginatie)

```tsx
function ConcertFeed() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ['concerts', 'feed'],
    queryFn: ({ pageParam }) => fetchConcerts({ page: pageParam, limit: 20 }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage.nextPage ?? undefined,
  });

  return (
    <div>
      {data?.pages.flatMap(page =>
        page.items.map(concert => (
          <ConcertCard key={concert.id} concert={concert} />
        ))
      )}
      {hasNextPage && (
        <button onClick={() => fetchNextPage()} disabled={isFetchingNextPage}>
          {isFetchingNextPage ? 'Laden...' : 'Meer laden'}
        </button>
      )}
    </div>
  );
}
```

---

## Prefetching

Data alvast laden voordat de gebruiker het nodig heeft:

```tsx
function ConcertLink({ id, name }: { id: string; name: string }) {
  const queryClient = useQueryClient();

  return (
    <Link
      to={`/concerts/${id}`}
      onMouseEnter={() => {
        // Prefetch bij hover
        queryClient.prefetchQuery({
          queryKey: ['concerts', id],
          queryFn: () => fetchConcert(id),
          staleTime: 60 * 1000,  // 1 minuut
        });
      }}
    >
      {name}
    </Link>
  );
}
```

---

## DevTools

```tsx
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MyApp />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

De DevTools tonen alle actieve queries, hun status, cache data, en timing. Vergelijkbaar met Redux DevTools maar voor server state.

---

## Samenvatting

| Concept | Angular (Signals) | TanStack Query |
|---------|------------------|---------------|
| GET request | `resource()` / `rxResource()` | `useQuery({ queryKey, queryFn })` |
| POST/PUT/DELETE | `HttpClient.post()` + `signal.update()` | `useMutation({ mutationFn })` |
| Loading state | `resource().isLoading()` | `isPending` / `isFetching` |
| Error handling | `resource().error()` | `isError` + `error` |
| Caching | Zelf bouwen met signals | Automatisch met `staleTime` |
| Refetch | `resource().reload()` | Automatisch bij focus, mount, invalidatie |
| Cancel | `DestroyRef` / `takeUntilDestroyed()` | Automatisch bij unmount |
| Deduplicatie | Zelf bouwen | Automatisch |
| Dependent queries | Signal als `request` in `resource()` | `enabled` flag |

> **AI Tip**: Specificeer TanStack Query wanneer je AI data fetching laat implementeren: *"Gebruik useQuery van @tanstack/react-query voor het ophalen van de concertenlijst. Voeg useMutation toe voor het aanmaken van een nieuw concert met cache invalidatie na succes."*

---

[← Vorige: React Router](./08-react-router.md) | [Volgende: TanStack Router →](./10-tanstack-router.md)
