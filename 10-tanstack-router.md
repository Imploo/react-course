# 10 — TanStack Router: Type-Safe Routing

> TanStack Router is het type-safe alternatief voor React Router. Als TypeScript-liefhebber (en dat ben je als Angular developer) zul je dit waarderen — alles is getypt, van route params tot search params tot loader data.

---

## Waarom TanStack Router?

| Feature | React Router v7 | TanStack Router |
|---------|-----------------|-----------------|
| Route params typed | Gedeeltelijk (auto-generated types) | 100% type-safe |
| Search params | Strings (`useSearchParams`) | Gevalideerd met Zod/schema |
| Loader data | Getypt via Route types | Getypt via route definitie |
| Link validation | Runtime | Compile-time |
| DevTools | Nee | Ja |

**Angular parallel**: TanStack Router is voor React wat een hypothetische "Angular Router met 100% type-safe params" zou zijn.

---

## Setup

```tsx
import { createRouter, createRoute, createRootRoute } from '@tanstack/react-router';

// 1. Root route
const rootRoute = createRootRoute({
  component: RootLayout,
});

// 2. Child routes
const indexRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: '/',
  component: HomePage,
});

const concertsRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'concerts',
  component: ConcertsLayout,
});

const concertDetailRoute = createRoute({
  getParentRoute: () => concertsRoute,
  path: '$concertId',  // $ = dynamic param
  component: ConcertDetail,
  loader: async ({ params }) => {
    // params.concertId is volledig getypt!
    return { concert: await fetchConcert(params.concertId) };
  },
});

// 3. Route tree
const routeTree = rootRoute.addChildren([
  indexRoute,
  concertsRoute.addChildren([concertDetailRoute]),
]);

// 4. Router aanmaken
const router = createRouter({ routeTree });

// 5. Type registratie (voor globale type-safety)
declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router;
  }
}

// 6. Render
function App() {
  return <RouterProvider router={router} />;
}
```

---

## File-Based Routing

Net als Next.js biedt TanStack Router file-based routing:

```
src/
  routes/
    __root.tsx            → Root layout
    index.tsx             → /
    about.tsx             → /about
    concerts/
      index.tsx           → /concerts
      $concertId.tsx      → /concerts/:concertId
    _layout.tsx           → Pathless layout (shared UI)
    _layout/
      settings.tsx        → /settings (gewrapped in _layout)
```

---

## Type-Safe Search Params

Dit is de killer feature. Vergelijk:

### React Router (niet type-safe)

```tsx
function ConcertList() {
  const [searchParams, setSearchParams] = useSearchParams();
  const page = Number(searchParams.get('page')) || 1;     // string → manual parsing
  const sort = searchParams.get('sort') || 'date';        // geen validatie
  // ...
}
```

### TanStack Router (100% type-safe)

```tsx
import { z } from 'zod';

const concertsRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'concerts',
  // Validatie schema voor search params
  validateSearch: z.object({
    page: z.number().default(1),
    sort: z.enum(['date', 'name', 'venue']).default('date'),
    filter: z.string().optional(),
  }),
  component: ConcertsPage,
});

function ConcertsPage() {
  // search is volledig getypt: { page: number; sort: 'date' | 'name' | 'venue'; filter?: string }
  const { page, sort, filter } = concertsRoute.useSearch();

  const navigate = useNavigate();

  return (
    <div>
      <p>Pagina {page}, gesorteerd op {sort}</p>
      <button
        onClick={() =>
          navigate({
            search: (prev) => ({ ...prev, page: prev.page + 1 }),
            //                              ^^^ TypeScript weet dat page een number is!
          })
        }
      >
        Volgende pagina
      </button>
    </div>
  );
}
```

### Angular vergelijking

```typescript
// Angular: queryParams zijn altijd strings, geen validatie
this.route.queryParams.pipe(
  map(params => ({
    page: Number(params['page']) || 1,
    sort: params['sort'] || 'date',
  }))
);
```

TanStack Router valideert en transformeert search params automatisch met het schema.

---

## Type-Safe Links

TanStack Router valideert links op compile-time:

```tsx
// ✅ TypeScript weet dat dit een geldige route is
<Link to="/concerts/$concertId" params={{ concertId: '123' }}>
  Concert Details
</Link>

// ❌ TypeScript error: '/concertz' is geen geldige route
<Link to="/concertz">  {/* Compile-time error! */}

// ❌ TypeScript error: concertId is verplicht
<Link to="/concerts/$concertId" params={{}}>  {/* Error: missing concertId */}

// ✅ Search params ook type-safe
<Link
  to="/concerts"
  search={{ page: 2, sort: 'name' }}  // Getypt!
>
  Pagina 2
</Link>
```

---

## Data Loading

### Loaders (type-safe)

```tsx
const concertDetailRoute = createRoute({
  getParentRoute: () => concertsRoute,
  path: '$concertId',
  loader: async ({ params }) => {
    const concert = await fetchConcert(params.concertId);
    return { concert };
  },
  component: ConcertDetail,
});

function ConcertDetail() {
  // loaderData is getypt als { concert: Concert }
  const { concert } = concertDetailRoute.useLoaderData();
  return <h1>{concert.name}</h1>;
}
```

### Integratie met TanStack Query

De aanbevolen aanpak is om TanStack Query te gebruiken binnen de router loaders:

```tsx
const router = createRouter({
  routeTree,
  context: {
    queryClient,  // Beschikbaar in alle loaders
  },
});

const concertsRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'concerts',
  loader: async ({ context: { queryClient } }) => {
    // Gebruik queryClient.ensureQueryData om de cache te vullen
    await queryClient.ensureQueryData({
      queryKey: ['concerts'],
      queryFn: fetchConcerts,
    });
  },
  component: ConcertsPage,
});

function ConcertsPage() {
  // Data komt uit de TanStack Query cache — al gevuld door de loader
  const { data: concerts } = useQuery({
    queryKey: ['concerts'],
    queryFn: fetchConcerts,
  });

  return (
    <ul>
      {concerts?.map(c => <li key={c.id}>{c.name}</li>)}
    </ul>
  );
}
```

**Waarom deze combo?**
- TanStack Router: type-safe routing + loader orchestratie
- TanStack Query: caching + background refetch + mutations

---

## beforeLoad: Route Guards

Het equivalent van Angular's `canActivate`:

```tsx
const protectedRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'dashboard',
  beforeLoad: async ({ context }) => {
    if (!context.auth.isAuthenticated) {
      throw redirect({ to: '/login' });
    }
  },
  component: Dashboard,
});
```

### Angular vergelijking

```typescript
// Angular guard
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  if (!auth.isAuthenticated()) {
    return inject(Router).createUrlTree(['/login']);
  }
  return true;
};
```

---

## Pending UI & Transitions

```tsx
function ConcertList() {
  const navigate = useNavigate();
  const { status } = useRouterState();

  return (
    <div>
      {/* Toon loading indicator tijdens route transitie */}
      {status === 'pending' && <LoadingBar />}

      <button onClick={() => navigate({ to: '/concerts', search: { page: 2 } })}>
        Pagina 2
      </button>
    </div>
  );
}
```

---

## Wanneer TanStack Router vs React Router?

| Kies TanStack Router als... | Kies React Router als... |
|-----------------------------|--------------------------|
| Je TypeScript maximaal wilt benutten | Je een eenvoudige SPA bouwt |
| Search params complex zijn | Je een full-stack framework wilt (Remix-style) |
| Je compile-time validatie wilt | Je team React Router al kent |
| Je met TanStack Query werkt | Je Server Components zwaar gebruikt |

---

## Vergelijkingstabel

| Concept | Angular Router | TanStack Router |
|---------|---------------|-----------------|
| Route params | `string` (handmatig parsen) | Volledig getypt |
| Search params | `string` (handmatig parsen) | Schema-validatie (Zod) |
| Link validatie | Runtime errors | Compile-time errors |
| Guards | `canActivate` | `beforeLoad` |
| Resolver | `resolve` | `loader` |
| Lazy loading | `loadChildren` | Ingebouwde code splitting |
| DevTools | Nee | Ja |

> **AI Tip**: Als je een type-safe project wilt, vraag specifiek om TanStack Router + Query: *"Gebruik TanStack Router met file-based routing. Definieer search params met Zod validatie. Gebruik TanStack Query in de loaders via queryClient.ensureQueryData."*

---

[← Vorige: TanStack Query](./09-tanstack-query.md) | [Volgende: Next.js Fundamentals →](./11-nextjs-fundamentals.md)
