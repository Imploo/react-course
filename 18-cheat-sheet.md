# 18 — Cheat Sheet: Angular → React

> Je dagelijkse referentie. Print dit uit, bookmark het, of houd het open naast je editor.

---

## Component Basics

| Angular (Signals) | React |
|-------------------|-------|
| `@Component({ selector, template, styles })` | `function MyComponent() { return <JSX /> }` |
| `name = input<string>()` | `{ name }: { name: string }` (props) |
| `name = input.required<string>()` | `name: string` (TypeScript verplicht) |
| `onClick = output<void>()` | `{ onClick }: { onClick: () => void }` (callback prop) |
| `value = model<string>()` (two-way) | `value` + `onChange` props |
| `{{ value() }}` interpolatie | `{value}` in JSX |
| `[property]="value()"` | `property={value}` |
| `(event)="handler()"` | `onEvent={handler}` |
| `@if (condition()) { }` | `{condition && <El />}` |
| `@for (item of items(); track item.id) { }` | `{items.map(item => <El key={id} />)}` |
| `@switch (value()) { @case ... }` | Ternary of switch in functie body |
| `<ng-content>` | `{children}` prop |
| `<ng-content select="[slot]">` | Named props: `header={<El />}` |
| `<ng-container>` | `<>...</>` (Fragment) |
| Pipes: `{{ value() \| date }}` | Functies: `{formatDate(value)}` |
| `class="static"` | `className="static"` |
| `[class.active]="isActive()"` | `className={isActive ? 'active' : ''}` |
| `[style.color]="color()"` | `style={{ color }}` |
| `viewChild<ElementRef>('ref')` | `useRef()` + `ref={myRef}` |

---

## State & Lifecycle

| Angular (Signals) | React |
|-------------------|-------|
| `signal(initialValue)` | `useState(initialValue)` |
| `signal.set(value)` | `setState(value)` |
| `signal.update(fn)` | `setState(prev => fn(prev))` |
| `computed(() => ...)` | Gewone variabele of `useMemo(() => ..., [deps])` |
| `effect(() => ...)` (auto-tracked) | `useEffect(() => ..., [deps])` (handmatige deps) |
| `afterNextRender(() => ...)` | `useEffect(() => { ... }, [])` |
| `afterRender(() => ...)` | `useEffect(() => { ... })` (elke render) |
| `DestroyRef.onDestroy(fn)` | `useEffect(() => { return () => cleanup }, [])` |
| `effect()` met `onCleanup(fn)` | `useEffect` return cleanup functie |
| Class property | `useRef(value)` (mutable, geen re-render) |

---

## Dependency Injection & Services

| Angular (Signals) | React |
|-------------------|-------|
| `@Injectable() class MyService` | Gewone functie of custom hook |
| `inject(MyService)` | `useContext(MyContext)` of Zustand store |
| `providedIn: 'root'` | Module-level export of Zustand `create()` |
| Service met `signal()` + `computed()` | Zustand store met selectors |
| `providers: [MyService]` (component scope) | `<MyContext value={...}>` |

---

## Routing

| Angular Router | React Router v7 | Next.js |
|----------------|-----------------|---------|
| `RouterModule.forRoot(routes)` | `createBrowserRouter(routes)` | File-based (`app/`) |
| `<router-outlet>` | `<Outlet />` | `{children}` in layout |
| `routerLink="/path"` | `<Link to="/path">` | `<Link href="/path">` |
| `routerLinkActive="active"` | `<NavLink className={...}>` | Custom met `usePathname()` |
| `router.navigate(['/path'])` | `navigate('/path')` | `router.push('/path')` |
| `ActivatedRoute.params` | `useParams()` | `params` prop (async) |
| `ActivatedRoute.queryParams` | `useSearchParams()` | `searchParams` prop (async) |
| `resolve: { data: resolver }` | `loader: async () => ...` | `async function` in Server Component |
| `canActivate` guard | Loader + `redirect()` | `proxy.ts` of loader redirect |
| `loadChildren` / `loadComponent` | `lazy()` | Automatisch per route |
| `path: '**'` wildcard | `path: '*'` | `not-found.tsx` |

---

## Data Fetching

| Angular (Signals) | React |
|-------------------|-------|
| `resource()` / `rxResource()` | TanStack Query `useQuery()` |
| `resource().value()` | `data` van useQuery |
| `resource().isLoading()` | `isPending` van useQuery |
| `resource().error()` | `isError` + `error` van useQuery |
| `resource().reload()` | `queryClient.invalidateQueries()` |
| `HttpClient.post()` + `signal.update()` | `useMutation()` + cache invalidatie |
| Dependent resource (signal als request) | Dependent query: `enabled: !!data` |
| Service-level signal cache | TanStack Query cache (automatisch) |
| `Promise.all()` in service | `Promise.all([...])` |
| `@defer` / lazy loading | `<Suspense>` boundary |

---

## Formulieren

| Angular (Signals) | React |
|-------------------|-------|
| Signals + `ngModel` / Reactive Forms | `useState` per veld of React Hook Form |
| Custom validators | Zod schema + Server Action validatie |
| `[ngModel]="name()" (ngModelChange)="name.set($event)"` | `value={name}` + `onChange={e => setName(e.target.value)}` |
| `<form (ngSubmit)="onSubmit()">` | `<form action={serverAction}>` |
| `isSubmitting = signal(false)` | `useActionState` → `isPending` |
| `errorMessage = signal('')` | `state.error` van useActionState |

---

## State Management

| Angular (Signals) | React |
|-------------------|-------|
| Service + `signal()` | Zustand store |
| `signal.set(value)` / `signal.update(fn)` | Zustand `set(state => ...)` |
| `computed(() => ...)` | Zustand selector: `useStore(s => s.value)` |
| `signal.asReadonly()` | Geen equivalent (props zijn altijd read-only) |
| NgRx SignalStore | Redux Toolkit (of Zustand) |
| SignalStore methods | Zustand actions in store |
| Losse `signal()`s (Jotai-style) | Jotai atoms |

---

## Next.js Specifiek

| Concept | Code |
|---------|------|
| Server Component | Standaard (geen directive) |
| Client Component | `'use client'` bovenaan bestand |
| Server Action | `'use server'` in functie of bestand |
| Dynamische route | `app/concerts/[id]/page.tsx` |
| Layout | `app/layout.tsx` met `{ children }` |
| Loading state | `app/loading.tsx` of `<Suspense>` |
| Error boundary | `app/error.tsx` ('use client' verplicht) |
| 404 pagina | `app/not-found.tsx` |
| API route | `app/api/route.ts` (GET, POST, etc.) |
| Middleware/Proxy | `proxy.ts` in project root |
| Metadata | `export const metadata = { title: '...' }` |
| Image | `import Image from 'next/image'` |
| Font | `import { Inter } from 'next/font/google'` |
| Env variable (server) | `process.env.SECRET` |
| Env variable (client) | `process.env.NEXT_PUBLIC_KEY` |

---

## Hooks Quick Reference

| Hook | Doel | Angular equivalent |
|------|------|--------------------|
| `useState(init)` | Lokale state | `signal(init)` |
| `useEffect(fn, [deps])` | Side effects | `effect(() => ...)` (auto-tracked) |
| `useRef(init)` | DOM ref / mutable value | `viewChild()` / class property |
| `useContext(Ctx)` | Globale waarden lezen | `inject(Service)` |
| `useReducer(fn, init)` | Complexe state | NgRx SignalStore |
| `useMemo(fn, [deps])` | Cache berekening | `computed(() => ...)` |
| `useCallback(fn, [deps])` | Cache functie | Niet nodig (Angular) |
| `useId()` | Unieke ID | Geen equivalent |
| `useActionState(fn, init)` | Form action state | `signal()` + handmatig |
| `useFormStatus()` | Form pending state | `isSubmitting = signal(false)` |
| `useOptimistic(state, fn)` | Optimistic update | Handmatig met signals |
| `use(promise/context)` | Resolve in render | `resource().value()` |
| `useTransition()` | Non-blocking updates | Geen direct equivalent |
| `useDeferredValue(val)` | Deferred rendering | Geen direct equivalent |

---

## Project Setup Commands

```bash
# Next.js (aanbevolen)
npx create-next-app@latest my-app

# React Router v7 (framework mode)
npx create-react-router@latest my-app

# Vite (SPA)
npm create vite@latest my-app -- --template react-ts

# shadcn/ui toevoegen
npx shadcn@latest init
npx shadcn@latest add button card dialog table

# TanStack Query toevoegen
npm install @tanstack/react-query @tanstack/react-query-devtools

# Zustand toevoegen
npm install zustand

# Prisma ORM
npm install prisma @prisma/client
npx prisma init
```

---

## Mentaal Model: De Kern

```
Angular (Signals)               React
─────────────────               ─────
DI + inject()                   Imports + Functies
Templates + @if/@for            JSX (JavaScript)
signal() + computed()           useState + useMemo
effect() + afterNextRender()    useEffect
Services + signal cache         Hooks + TanStack Query
Signal-based reactivity         Re-render Cycle (coarse-grained)
input() / output() / model()   Props + Callback Props (one-way)
Function Components (signal)    Function Components (hooks)
Angular CLI                     Next.js / Vite
Angular SSR                     Server Components
resource() / rxResource()       useQuery() / Server Component await
```

### Het Grote Verschil: Reactivity Model

```
Angular Signals:  signal.set() → ALLEEN de DOM-bindings die de signal lezen updaten
                  De component functie draait NIET opnieuw

React Hooks:      setState() → DE HELE component functie draait opnieuw
                  React diff't het resultaat en update alleen gewijzigde DOM
```

---

> **Dit is het einde van de cursus.** Je hebt nu de kennis om React code te lezen, te begrijpen, en AI effectief te instrueren bij het bouwen van React applicaties. Succes!

[← Vorige: AI-Driven Development](./17-ai-driven-development.md) | [Terug naar Index →](./00-index.md)
