# 11 — Next.js: App Router Fundamentals

> Next.js is het meest populaire React meta-framework. Als Angular developer kun je het vergelijken met Angular Universal + Angular CLI + veel meer. Dit hoofdstuk behandelt de basis van de App Router.

---

## Wat is Next.js?

Next.js is een full-stack React framework dat biedt:

| Feature | Angular equivalent |
|---------|-------------------|
| File-based routing | Geen (Angular CLI heeft geen auto-routing) |
| Server-Side Rendering | Angular Universal |
| Static Site Generation | Angular prerendering |
| API routes | Express backend |
| Image optimization | Geen ingebouwd |
| Built-in CSS/Tailwind | Angular CLI + `styles` |

**Huidige versie**: Next.js 16 (februari 2026)

---

## Project Structuur

```
my-app/
  app/                    ← App Router directory
    layout.tsx            ← Root layout (verplicht)
    page.tsx              ← Home page (/)
    loading.tsx           ← Loading UI
    error.tsx             ← Error boundary
    not-found.tsx         ← 404 pagina
    globals.css           ← Globale styles
    blog/
      layout.tsx          ← Blog layout
      page.tsx            ← /blog
      [slug]/
        page.tsx          ← /blog/:slug
    api/
      route.ts            ← API route
  public/                 ← Statische bestanden
  next.config.ts          ← Configuratie
```

### Starten

```bash
npx create-next-app@latest my-app
cd my-app
npm run dev    # Of: next dev --turbo (met Turbopack)
```

---

## File-Based Routing

Routes worden bepaald door de mappenstructuur in de `app/` directory:

| Bestand | URL |
|---------|-----|
| `app/page.tsx` | `/` |
| `app/about/page.tsx` | `/about` |
| `app/blog/page.tsx` | `/blog` |
| `app/blog/[slug]/page.tsx` | `/blog/:slug` (dynamisch) |
| `app/shop/[...slug]/page.tsx` | `/shop/*` (catch-all) |
| `app/(marketing)/pricing/page.tsx` | `/pricing` (route group — haakjes in mapnaam) |

### Speciale Bestanden

| Bestand | Doel |
|---------|------|
| `page.tsx` | De pagina UI — **verplicht** om een route te activeren |
| `layout.tsx` | Gedeelde layout die kinderen wrapt |
| `loading.tsx` | Loading UI (automatisch in `<Suspense>`) |
| `error.tsx` | Error boundary (moet Client Component zijn) |
| `not-found.tsx` | 404 pagina |
| `route.ts` | API Route Handler |

---

## Layouts

Layouts zijn gedeelde UI die behouden blijft bij navigatie. Ze re-renderen **niet** wanneer child routes veranderen.

```tsx
// app/layout.tsx — Root layout (VERPLICHT)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="nl">
      <body>
        <nav>
          <Link href="/">Home</Link>
          <Link href="/blog">Blog</Link>
        </nav>
        <main>{children}</main>
      </body>
    </html>
  );
}
```

```tsx
// app/blog/layout.tsx — Nested layout
export default function BlogLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="blog-container">
      <aside>
        <BlogSidebar />
      </aside>
      <section>{children}</section>
    </div>
  );
}
```

### Angular vergelijking

```
Angular:  AppComponent → <router-outlet> → child component
Next.js:  app/layout.tsx → {children} → app/page.tsx
```

Layouts in Next.js zijn krachtiger dan Angular's component hierarchy:
- Ze worden **nooit** opnieuw gerenderd bij navigatie
- State in layouts blijft behouden
- Ze kunnen hun eigen data laden

---

## Pagina's

Elke `page.tsx` definieert de UI voor een route:

```tsx
// app/page.tsx — Home pagina
export default function HomePage() {
  return (
    <div>
      <h1>Welkom</h1>
      <p>Dit is de homepagina.</p>
    </div>
  );
}
```

### Dynamische Routes

```tsx
// app/blog/[slug]/page.tsx
export default async function BlogPost({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;  // ⚠️ Next.js 15+: params is async!
  const post = await getPost(slug);

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

**Let op**: Sinds Next.js 15 zijn `params` en `searchParams` **Promises** die je moet `await`en.

---

## Navigatie

### Link Component

```tsx
import Link from 'next/link';

// Declaratieve navigatie
<Link href="/blog/mijn-eerste-post">Lees meer</Link>

// Met dynamische href
<Link href={`/blog/${post.slug}`}>{post.title}</Link>

// Prefetching is standaard aan (in productie)
<Link href="/about" prefetch={false}>Over ons</Link>
```

### Programmatische Navigatie

```tsx
'use client';
import { useRouter } from 'next/navigation';

function SearchButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.push('/search?q=react')}>
      Zoeken
    </button>
  );
}
```

### Angular vergelijking

| Angular | Next.js |
|---------|---------|
| `routerLink="/path"` | `<Link href="/path">` |
| `router.navigate(['/path'])` | `router.push('/path')` |
| `router.navigate(['/path'], { queryParams: {} })` | `router.push('/path?key=value')` |

---

## Loading States

### Route-level loading

```tsx
// app/blog/loading.tsx
export default function BlogLoading() {
  return <div className="animate-pulse">Blog laden...</div>;
}
```

Next.js wrapt de `page.tsx` automatisch in een `<Suspense>` boundary met `loading.tsx` als fallback.

### Granulaire loading met Suspense

```tsx
// app/blog/page.tsx
import { Suspense } from 'react';

export default function BlogPage() {
  return (
    <div>
      <h1>Blog</h1>
      {/* Snelle content meteen zichtbaar */}
      <FeaturedPost />

      {/* Langzame content streamt later */}
      <Suspense fallback={<p>Recente posts laden...</p>}>
        <RecentPosts />
      </Suspense>

      <Suspense fallback={<p>Categorieën laden...</p>}>
        <Categories />
      </Suspense>
    </div>
  );
}
```

---

## Error Handling

```tsx
// app/blog/error.tsx — MOET een Client Component zijn
'use client';

export default function BlogError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <h2>Er ging iets mis!</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>Opnieuw proberen</button>
    </div>
  );
}
```

### Error boundary hiërarchie

```
app/
  error.tsx              ← Vangt fouten in page.tsx
  layout.tsx             ← NIET gevangen door error.tsx op hetzelfde niveau
  global-error.tsx       ← Vangt fouten in root layout
  blog/
    error.tsx            ← Vangt fouten in blog pages
    page.tsx
```

---

## Route Groups

Organiseer routes zonder de URL te beïnvloeden:

```
app/
  (marketing)/
    layout.tsx           ← Shared marketing layout
    page.tsx             → /
    about/page.tsx       → /about
    pricing/page.tsx     → /pricing
  (dashboard)/
    layout.tsx           ← Shared dashboard layout
    dashboard/page.tsx   → /dashboard
    settings/page.tsx    → /settings
```

De mappen met `()` verschijnen **niet** in de URL.

---

## Metadata

```tsx
// Statische metadata
export const metadata = {
  title: 'Mijn Blog',
  description: 'Een blog over React',
};

// Dynamische metadata
export async function generateMetadata({ params }: Props) {
  const { slug } = await params;
  const post = await getPost(slug);
  return {
    title: post.title,
    description: post.summary,
  };
}
```

### Angular vergelijking

```typescript
// Angular: Title en Meta services
constructor(private title: Title, private meta: Meta) {
  this.title.setTitle('Mijn Blog');
  this.meta.addTag({ name: 'description', content: 'Een blog over React' });
}
```

Next.js maakt dit declaratief — exporteer een object of functie.

---

## Form Component (Next.js 15+)

Next.js biedt een verbeterd `<Form>` component uit `next/form` dat HTML forms uitbreidt met prefetching en client-side navigatie:

```tsx
import Form from 'next/form';

function SearchBar() {
  return (
    <Form action="/search">
      <input name="q" placeholder="Zoeken..." />
      <button type="submit">Zoek</button>
    </Form>
  );
}
```

**Voordelen boven een gewoon `<form>`**:
- **Prefetching**: De doelpagina wordt alvast geladen bij hover
- **Client-side navigatie**: Geen full page reload
- **Progressieve enhancement**: Werkt ook zonder JavaScript

---

## Route Props Type Helpers (Next.js 16+)

Next.js 16 biedt globaal beschikbare TypeScript helpers voor route props:

```tsx
// Volledig getypte route props
export default async function Page(props: PageProps<'/blog/[slug]'>) {
  const { slug } = await props.params;
  return <h1>Blog post: {slug}</h1>;
}

export default function Layout(props: LayoutProps<'/blog/[slug]'>) {
  return <div>{props.children}</div>;
}
```

---

## Turbopack

Turbopack is de Rust-gebaseerde opvolger van Webpack in Next.js:

```bash
next dev --turbo   # Turbopack voor development
```

**Performance** (vergeleken met Webpack):
- Tot **76.7% snellere** dev server startup
- Tot **96.3% snellere** Hot Module Replacement (HMR)

Turbopack is stabiel voor development sinds Next.js 15. Gebruik het standaard voor een snellere development ervaring.

---

## API Route Handlers

```tsx
// app/api/concerts/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  const concerts = await db.concerts.findMany();
  return NextResponse.json(concerts);
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  const concert = await db.concerts.create({ data: body });
  return NextResponse.json(concert, { status: 201 });
}
```

**Wanneer Route Handlers vs Server Actions?**
- **Route Handlers**: Webhooks, publieke APIs, third-party integraties
- **Server Actions**: Formulier submissions, mutaties vanuit je app (zie H13)

---

## Proxy (voorheen Middleware)

Sinds Next.js 16 heet `middleware.ts` nu `proxy.ts`:

```tsx
// proxy.ts (in de project root)
import { NextResponse, NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  // Auth check
  const token = request.cookies.get('session');
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/settings/:path*'],
};
```

---

## Samenvatting: Next.js voor Angular Developers

| Angular | Next.js |
|---------|---------|
| `ng new my-app` | `npx create-next-app@latest` |
| `angular.json` | `next.config.ts` |
| `AppModule` / standalone | `app/layout.tsx` |
| `RouterModule.forRoot()` | File-based routing in `app/` |
| `<router-outlet>` | `{children}` in layout |
| `routerLink` | `<Link href="...">` |
| Route resolver | Server Component async data fetch |
| Angular Universal | Ingebouwd (SSR is de standaard) |
| `HttpClient` | `fetch()` in Server Components |
| Route guard | `proxy.ts` of loader redirect |

> **AI Tip**: Bij het starten van een Next.js project, specificeer: *"Maak een Next.js 16 project met App Router, TypeScript, Tailwind CSS en shadcn/ui. Gebruik Server Components waar mogelijk en Client Components alleen voor interactieve UI."*

---

[← Vorige: TanStack Router](./10-tanstack-router.md) | [Volgende: Server & Client Components →](./12-server-client-components.md)
