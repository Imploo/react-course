# 08 — React Router v7

> React Router v7 is het resultaat van de Remix-merger. Het is nu zowel een client-side routing library als een full-stack framework. Dit hoofdstuk behandelt beide modes.

---

## Achtergrond: Remix + React Router = v7

React Router v7 (eind 2024) absorbeerde het Remix framework. Er zijn nu twee modes:

| Mode | Beschrijving | Vergelijkbaar met |
|------|-------------|-------------------|
| **Library Mode** | Client-side SPA routing | Angular Router |
| **Framework Mode** | Full-stack met SSR, loaders, actions | Angular Universal + NgRx effects |

---

## Library Mode: SPA Routing

### Setup

```tsx
import { createBrowserRouter, RouterProvider } from 'react-router';

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      { index: true, element: <Home /> },
      { path: 'about', element: <About /> },
      {
        path: 'concerts',
        element: <ConcertsLayout />,
        children: [
          { index: true, element: <ConcertList /> },
          { path: ':id', element: <ConcertDetail />, loader: concertLoader },
        ],
      },
      { path: '*', element: <NotFound /> },
    ],
  },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

### Angular vergelijking

```typescript
// Angular Router
const routes: Routes = [
  {
    path: '',
    component: RootLayout,
    children: [
      { path: '', component: Home },
      { path: 'about', component: About },
      {
        path: 'concerts',
        component: ConcertsLayout,
        children: [
          { path: '', component: ConcertList },
          { path: ':id', component: ConcertDetail, resolve: { concert: concertResolver } },
        ],
      },
      { path: '**', component: NotFound },
    ],
  },
];
```

**Herkenning**: De structuur is bijna identiek. Belangrijkste verschillen:
- `element` in plaats van `component` — je geeft JSX mee, niet een class
- `index: true` in plaats van `path: ''` voor index routes
- `*` in plaats van `**` voor wildcard
- `loader` in plaats van `resolve`

---

## Nested Routes & Outlet

Net als Angular's `<router-outlet>`:

```tsx
function RootLayout() {
  return (
    <div>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/concerts">Concerts</Link>
      </nav>
      <main>
        <Outlet />  {/* Child routes renderen hier */}
      </main>
    </div>
  );
}

function ConcertsLayout() {
  return (
    <div>
      <h1>Concerts</h1>
      <Outlet />  {/* ConcertList of ConcertDetail */}
    </div>
  );
}
```

### Navigatie

```tsx
import { Link, NavLink, useNavigate } from 'react-router';

// Declaratief
<Link to="/concerts/123">Details</Link>

// Met active styling
<NavLink
  to="/concerts"
  className={({ isActive }) => isActive ? 'active' : ''}
>
  Concerts
</NavLink>

// Programmatisch (vergelijkbaar met router.navigate in Angular)
function MyComponent() {
  const navigate = useNavigate();

  const handleClick = () => {
    navigate('/concerts/123');
    // Of relatief:
    navigate('../');
    // Of met state:
    navigate('/login', { state: { from: '/protected' } });
  };
}
```

---

## Loaders: Data Laden voor de Route

Loaders zijn het React Router equivalent van Angular's `resolve`.

### Client-side Loader (Library Mode)

```tsx
// Loader functie
async function concertLoader({ params }: { params: { id: string } }) {
  const res = await fetch(`/api/concerts/${params.id}`);
  if (!res.ok) throw new Response('Not Found', { status: 404 });
  return res.json();
}

// Route configuratie
{ path: ':id', element: <ConcertDetail />, loader: concertLoader }

// In het component — data is al geladen!
function ConcertDetail() {
  const concert = useLoaderData() as Concert;
  return <h1>{concert.name}</h1>;
}
```

### Server Loader (Framework Mode)

```tsx
// app/routes/concerts.$id.tsx
import type { Route } from './+types/concerts.$id';

export async function loader({ params }: Route.LoaderArgs) {
  const concert = await db.concerts.findUnique({ where: { id: params.id } });
  if (!concert) throw new Response('Not Found', { status: 404 });
  return { concert };
}

export default function ConcertDetail({ loaderData }: Route.ComponentProps) {
  const { concert } = loaderData;  // Volledig getypt!
  return <h1>{concert.name}</h1>;
}
```

### Parallel Loading

Geneste route loaders draaien **parallel** — net als Promise.all:

```
URL: /concerts/123
├── RootLayout loader ──────────┐
├── ConcertsLayout loader ──────┤── Alle 3 tegelijk!
└── ConcertDetail loader ───────┘
```

In Angular moet je dit handmatig orchestreren. React Router doet het automatisch.

---

## Actions: Mutaties Afhandelen

Actions zijn het equivalent van Angular form submissions + HTTP calls.

```tsx
// Framework Mode: app/routes/concerts.new.tsx
import { redirect } from 'react-router';
import type { Route } from './+types/concerts.new';

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const name = formData.get('name') as string;
  const venue = formData.get('venue') as string;

  const concert = await db.concerts.create({ data: { name, venue } });
  return redirect(`/concerts/${concert.id}`);
}

export default function NewConcert() {
  const navigation = useNavigation();
  const isSubmitting = navigation.state === 'submitting';

  return (
    <Form method="post">
      <input name="name" placeholder="Naam" required />
      <input name="venue" placeholder="Locatie" required />
      <button disabled={isSubmitting}>
        {isSubmitting ? 'Opslaan...' : 'Aanmaken'}
      </button>
    </Form>
  );
}
```

**Key concept**: Na een action draait React Router automatisch alle loaders opnieuw (revalidation). Je data is altijd up-to-date.

---

## Deferred Data (Streaming)

Laad kritieke data meteen, stream minder belangrijke data later:

```tsx
import { Suspense } from 'react';
import { Await } from 'react-router';

export async function loader({ params }: Route.LoaderArgs) {
  // Kritiek: await → blokkeert render
  const concert = await db.concerts.findUnique({ where: { id: params.id } });

  // Niet-kritiek: NIET awaiten → streamt later
  const reviewsPromise = db.reviews.findMany({ where: { concertId: params.id } });

  return { concert, reviews: reviewsPromise };
}

export default function ConcertDetail({ loaderData }: Route.ComponentProps) {
  return (
    <div>
      <h1>{loaderData.concert.name}</h1>

      {/* Reviews laden async met loading state */}
      <Suspense fallback={<p>Reviews laden...</p>}>
        <Await resolve={loaderData.reviews}>
          {(reviews) => (
            <ul>
              {reviews.map(r => <li key={r.id}>{r.text}</li>)}
            </ul>
          )}
        </Await>
      </Suspense>
    </div>
  );
}
```

---

## Fetchers: Mutaties zonder Navigatie

Voor operaties die geen paginanavigatie vereisen (like buttons, toggles):

```tsx
function LikeButton({ concertId }: { concertId: string }) {
  const fetcher = useFetcher();
  const isLiking = fetcher.state === 'submitting';

  return (
    <fetcher.Form method="post" action="/api/likes">
      <input type="hidden" name="concertId" value={concertId} />
      <button disabled={isLiking}>
        {isLiking ? '❤️ ...' : '🤍 Like'}
      </button>
    </fetcher.Form>
  );
}
```

**Angular parallel**: Dit is vergelijkbaar met een click handler die een HTTP POST doet zonder de route te veranderen.

---

## Error Handling

```tsx
// Route configuratie met error boundary
{
  path: ':id',
  element: <ConcertDetail />,
  loader: concertLoader,
  errorElement: <ConcertError />,
}

// Error component
function ConcertError() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return <p>Fout {error.status}: {error.statusText}</p>;
  }

  return <p>Er ging iets mis.</p>;
}
```

---

## Framework Mode: File-Based Routing

In framework mode worden routes gedefinieerd door de bestandsstructuur:

```
app/
  routes/
    _index.tsx              → /
    about.tsx               → /about
    concerts.tsx            → /concerts (layout)
    concerts._index.tsx     → /concerts (index)
    concerts.$id.tsx        → /concerts/:id
    $.tsx                   → catch-all (404)
```

Of via `routes.ts` configuratie:

```tsx
// app/routes.ts
import { type RouteConfig, route, index, layout } from '@react-router/dev/routes';

export default [
  index('routes/home.tsx'),
  route('about', 'routes/about.tsx'),
  layout('routes/concerts-layout.tsx', [
    index('routes/concerts-index.tsx'),
    route(':id', 'routes/concert-detail.tsx'),
  ]),
] satisfies RouteConfig;
```

---

## Vergelijkingstabel

| Concept | Angular Router | React Router v7 |
|---------|---------------|-----------------|
| Route config | `Routes` array | `createBrowserRouter` / file-based |
| Outlet | `<router-outlet>` | `<Outlet />` |
| Link | `routerLink` | `<Link to="...">` |
| Active class | `routerLinkActive` | `<NavLink className={({isActive}) => ...}>` |
| Programmatisch | `router.navigate()` | `useNavigate()` |
| Route params | `ActivatedRoute.params` | `useParams()` |
| Query params | `ActivatedRoute.queryParams` | `useSearchParams()` |
| Resolver | `resolve: { data: resolver }` | `loader` functie |
| Guard | `canActivate` | Loader die redirect gooit |
| Lazy loading | `loadChildren` / `loadComponent` | `lazy()` in route config |
| Wildcard | `path: '**'` | `path: '*'` |

> **AI Tip**: Specificeer welke mode je wilt: *"Gebruik React Router v7 in library mode met createBrowserRouter. Maak nested routes voor /dashboard met een sidebar layout. Voeg loaders toe voor data fetching."*

---

[← Vorige: Styling](./07-styling.md) | [Volgende: TanStack Query →](./09-tanstack-query.md)
