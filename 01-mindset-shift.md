# 01 — Van Angular naar React: De Mindset Shift

> Je kent Angular. Je kent TypeScript, dependency injection, signals, en het moderne Angular ecosysteem.
> React doet veel anders — maar met je Signals-kennis ben je dichterbij dan je denkt.

---

## De Kern van het Verschil

| Aspect | Angular | React |
|--------|---------|-------|
| **Filosofie** | Framework — alles ingebouwd | Library — kies je eigen stack |
| **Rendering** | Signal-based reactivity (fine-grained) | Re-render hele component functie (reconciliation) |
| **Templates** | HTML met `@if`, `@for`, `@switch` | JSX — JavaScript dat HTML retourneert |
| **Components** | Classes met decorators (`@Component`) | Functies die JSX retourneren |
| **Data flow** | Signals + `model()` two-way binding | One-way data flow (props down, callbacks up) |
| **DI** | Ingebouwd DI-systeem met `inject()` | Niet nodig — functies, imports, Context |
| **State** | `signal()`, `computed()`, services | `useState`, `useMemo`, hooks |
| **Side effects** | `effect()`, `afterNextRender()` | `useEffect` hook |
| **CLI** | `ng generate`, `ng serve` | Geen officiële CLI — frameworks (Next.js, Vite) nemen dit over |

---

## Het React Mental Model

### Angular denkt in: signals, services, en dependency injection

```typescript
// Angular: signal-based component met service
@Injectable({ providedIn: 'root' })
export class ConcertService {
  private concerts = signal<Concert[]>([]);
  private http = inject(HttpClient);

  allConcerts = this.concerts.asReadonly();

  loadConcerts() {
    this.http.get<Concert[]>('/api/concerts').subscribe(data => {
      this.concerts.set(data);
    });
  }
}

@Component({
  selector: 'app-concerts',
  template: `
    @for (concert of concertService.allConcerts(); track concert.id) {
      <li>{{ concert.name }}</li>
    }
  `,
})
export class ConcertsComponent {
  concertService = inject(ConcertService);

  constructor() {
    this.concertService.loadConcerts();
  }
}
```

### React denkt in: functies, compositie, en hooks

```tsx
// React: gewoon functies en imports — geen class, geen DI, geen service
function useConcerts() {
  const [concerts, setConcerts] = useState<Concert[]>([]);
  useEffect(() => {
    fetch('/api/concerts')
      .then(res => res.json())
      .then(setConcerts);
  }, []);
  return concerts;
}

function ConcertsPage() {
  const concerts = useConcerts();
  return <ul>{concerts.map(c => <li key={c.id}>{c.name}</li>)}</ul>;
}
```

**Belangrijk inzicht**: In React is alles een functie. Components zijn functies. Hooks zijn functies. Er is geen klasse-hiërarchie, geen DI-container, geen module-systeem. Je importeert wat je nodig hebt en composeert functies.

---

## Signals vs Hooks: Dichter bij Elkaar dan je Denkt

Met Angular Signals is de afstand tot React aanzienlijk kleiner geworden:

| Concept | Angular Signals | React Hooks |
|---------|----------------|-------------|
| State declareren | `count = signal(0)` | `const [count, setCount] = useState(0)` |
| State updaten | `count.set(5)` / `count.update(n => n+1)` | `setCount(5)` / `setCount(n => n+1)` |
| Derived/computed | `double = computed(() => count() * 2)` | `const double = useMemo(() => count * 2, [count])` |
| Side effects | `effect(() => console.log(count()))` | `useEffect(() => console.log(count), [count])` |
| Lezen | `count()` (functie-aanroep) | `count` (gewone variabele) |

### Het Cruciale Verschil: Granulariteit

```typescript
// Angular: signal update → ALLEEN het DOM-element dat count() leest wordt geüpdatet
// De hele component functie draait NIET opnieuw
@Component({
  template: `<p>{{ count() }}</p><p>{{ name() }}</p>`
})
export class MyComponent {
  count = signal(0);
  name = signal('Jan');  // Verandert niet als count verandert
}
```

```tsx
// React: setState → DE HELE COMPONENT FUNCTIE draait opnieuw
// Alles wordt herberekend, React diff't het resultaat
function MyComponent() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('Jan');

  // Bij setCount(1): deze hele functie draait opnieuw
  // name wordt opnieuw gelezen (maar is onveranderd)
  return (
    <>
      <p>{count}</p>
      <p>{name}</p>
    </>
  );
}
```

**Angular Signals** = fine-grained reactivity (alleen wat veranderd is wordt geüpdatet)
**React Hooks** = coarse-grained reactivity (hele component re-rendert, React diff't het resultaat)

> Dit is het grootste architecturale verschil. In Angular hoef je je geen zorgen te maken over onnodige herberekeningen — signals tracken automatisch wat waar gebruikt wordt. In React moet je soms nadenken over re-render optimalisatie (hoewel de React Compiler dit grotendeels automatiseert — zie H16).

---

## Ecosysteem: Framework vs Library

Angular geeft je alles uit de doos:
- Router ✅
- HTTP client ✅
- Forms ✅
- Testing utilities ✅
- Build tooling ✅
- CLI ✅

React geeft je **alleen de UI-laag**. Voor al het andere kies je zelf:

| Wat je nodig hebt | Populaire React keuzes |
|-------------------|----------------------|
| Routing | React Router v7, TanStack Router |
| Data fetching | TanStack Query, SWR, fetch + Server Components |
| Forms | React Hook Form, Formik, native form actions |
| State management | Zustand, Jotai, Redux Toolkit, Context API |
| Styling | Tailwind CSS, CSS Modules, styled-components |
| Build tooling | Next.js, Vite, Turbopack |
| Testing | Vitest, React Testing Library, Playwright |

**Of** je kiest een meta-framework dat dit bundelt:
- **Next.js** — De meest populaire keuze (vergelijkbaar met Angular Universal, maar veel meer)
- **React Router v7 (Framework Mode)** — Remix reïncarnatie
- **TanStack Start** — Nieuw, type-safe full-stack

---

## Geen Modules, Geen DI

Dit is misschien de grootste cultuurschok. Angular heeft `NgModule` en een DI-systeem. React heeft... niets daarvan.

### Hoe React het oplost

| Angular concept | React equivalent |
|----------------|-----------------|
| `NgModule` | Bestaat niet — gewoon ES modules (`import`/`export`) |
| `@Injectable` service | Gewoon een functie of custom hook |
| `providers: [...]` | `Context` (voor globale state) of gewoon imports |
| `@Inject(TOKEN)` | Props, Context, of module-level imports |
| Lazy loading modules | `React.lazy()` + `Suspense`, of route-based code splitting |

```tsx
// React: "service" is gewoon een functie
export async function getConcerts(): Promise<Concert[]> {
  const res = await fetch('/api/concerts');
  return res.json();
}

// Of een hook als je state nodig hebt
export function useConcerts() {
  return useQuery({
    queryKey: ['concerts'],
    queryFn: getConcerts,
  });
}
```

---

## Rendering Model

### Angular: Change Detection

Angular detecteert veranderingen via Zone.js (of Signals in nieuwere versies) en update de DOM waar nodig. Je kunt dit tunen met `OnPush`, `detach`, etc.

### React: Re-renders

React werkt fundamenteel anders:

1. **State verandert** → component functie wordt opnieuw aangeroepen
2. **Nieuwe JSX** wordt gegenereerd (virtual DOM)
3. **React vergelijkt** oud en nieuw (reconciliation/diffing)
4. **Alleen de verschillen** worden naar de echte DOM geschreven

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  // Deze hele functie draait opnieuw bij elke state change
  console.log('Render!', count);

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```

**Key insight**: Een React component is een functie die bij elke render opnieuw wordt uitgevoerd. Variables, objecten, functies — alles wordt opnieuw aangemaakt. Dit is waarom hooks zoals `useMemo` en `useCallback` bestaan (maar de React Compiler maakt die grotendeels overbodig — zie hoofdstuk 16).

---

## One-Way Data Flow

Angular heeft two-way binding met `[(ngModel)]`. React heeft dat niet — en dat is bewust.

```
Angular:  Component ↔ Template ↔ Component (two-way)
React:    Parent → Child (props down) | Child → Parent (callbacks up)
```

```tsx
// React: parent stuurt data EN callback naar child
function Parent() {
  const [name, setName] = useState('');
  return <NameInput value={name} onChange={setName} />;
}

function NameInput({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return <input value={value} onChange={e => onChange(e.target.value)} />;
}
```

Dit voelt in het begin omslachtiger dan `[(ngModel)]`, maar het maakt de data flow expliciet en voorspelbaar.

---

## Samenvatting: Wat je moet onthouden

1. **React is een library, geen framework** — je kiest je eigen stack
2. **Alles is een functie** — components, hooks, utilities
3. **Geen DI** — gebruik imports, props, en Context
4. **One-way data flow** — props gaan naar beneden, events naar boven
5. **Re-renders zijn normaal** — React optimaliseert dit voor je
6. **JSX is JavaScript** — geen aparte template-taal, alles is expressies
7. **Het ecosysteem is je vriend** — Next.js, TanStack, etc. vullen React aan

> **Tip voor AI-driven development**: Als je AI instrueert om React te schrijven, denk dan in termen van "maak een functie die X retourneert" in plaats van "maak een component met een template die X doet." React denkt in functies en compositie.

---

[Volgende: JSX, Components & Props →](./02-jsx-components-props.md)
