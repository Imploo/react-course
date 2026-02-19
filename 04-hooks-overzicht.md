# 04 — Hooks Overzicht

> Hooks zijn het hart van React. Ze zijn vergelijkbaar met Angular's `signal()`, `computed()`, `effect()`, en `inject()` — maar dan als functies die je aanroept in een component. Dit hoofdstuk behandelt alle belangrijke hooks.

---

## De Regels van Hooks

Voordat we beginnen — twee onbreekbare regels:

1. **Roep hooks alleen aan op het top-level** van een component of custom hook. Niet in loops, conditionals, of geneste functies.
2. **Roep hooks alleen aan in React functies** — function components of custom hooks.

```tsx
// ❌ FOUT
function Bad({ condition }: { condition: boolean }) {
  if (condition) {
    const [count, setCount] = useState(0);  // Nooit in een if!
  }
}

// ✅ GOED
function Good({ condition }: { condition: boolean }) {
  const [count, setCount] = useState(0);  // Altijd op top-level
  // Gebruik condition later in de JSX
}
```

**Waarom?** React tracked hooks op basis van hun aanroetvolgorde. Als die volgorde verandert tussen renders, raakt React in de war.

---

## useEffect: Side Effects

`useEffect` is het werkpaard voor side effects — data fetching, subscriptions, DOM manipulatie, timers.

### Angular vergelijking

| Angular (modern) | React equivalent |
|-----------------|------------------|
| `effect(() => { ... })` | `useEffect(() => { ... }, [deps])` |
| `effect()` met cleanup: `onCleanup(fn)` | `useEffect(() => { return () => cleanup })` |
| `afterNextRender(() => { ... })` | `useEffect(() => { ... }, [])` (eenmalig na render) |
| `afterRender(() => { ... })` | `useEffect(() => { ... })` (na elke render) |
| `DestroyRef.onDestroy()` | Return value van `useEffect` (cleanup) |

**Key verschil**: Angular's `effect()` tracked automatisch welke signals het leest — geen dependency array nodig. React's `useEffect` vereist dat je **expliciet** opgeeft welke waarden het effect moet tracken via de dependency array.

### Syntax

```tsx
useEffect(() => {
  // Effect code — draait NA de render

  return () => {
    // Cleanup — draait voor de volgende effect-run of bij unmount
  };
}, [dependency1, dependency2]);  // Dependency array
```

### De Dependency Array

```tsx
// Draait bij ELKE render (bijna nooit wat je wilt)
useEffect(() => { ... });

// Draait alleen bij mount (1 keer)
useEffect(() => { ... }, []);

// Draait bij mount EN als userId verandert
useEffect(() => { ... }, [userId]);
```

### Voorbeelden

```tsx
// Data fetching (hoewel TanStack Query de voorkeur heeft — zie H9)
useEffect(() => {
  let cancelled = false;

  async function fetchData() {
    const res = await fetch(`/api/users/${userId}`);
    const data = await res.json();
    if (!cancelled) setUser(data);
  }

  fetchData();

  return () => { cancelled = true; };  // Cleanup bij unmount
}, [userId]);

// Event listener
useEffect(() => {
  const handler = (e: KeyboardEvent) => {
    if (e.key === 'Escape') setOpen(false);
  };
  window.addEventListener('keydown', handler);
  return () => window.removeEventListener('keydown', handler);
}, []);

// Document title
useEffect(() => {
  document.title = `${count} berichten`;
}, [count]);
```

### Veelgemaakte fout: Eindeloze loops

```tsx
// ❌ Object in dependency → elke render een nieuw object → effect draait altijd
useEffect(() => {
  fetch(`/api?filter=${JSON.stringify(filter)}`);
}, [filter]);  // Als filter = { status: 'active' } in de render → elke keer nieuw object!

// ✅ Gebruik primitieve waarden of useMemo
const filterKey = `${filter.status}-${filter.sort}`;
useEffect(() => {
  fetch(`/api?status=${filter.status}&sort=${filter.sort}`);
}, [filterKey]);
```

---

## useRef: Referenties zonder Re-render

`useRef` maakt een mutable container die **niet** een re-render triggert bij wijziging.

### Twee use cases

**1. DOM referenties** (vergelijkbaar met Angular's `@ViewChild`):

```tsx
function FocusInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    inputRef.current?.focus();  // Focus bij mount
  }, []);

  return <input ref={inputRef} />;
}
```

**2. Waarden onthouden tussen renders** (zonder re-render):

```tsx
function Timer() {
  const intervalRef = useRef<number | null>(null);

  const start = () => {
    intervalRef.current = window.setInterval(() => {
      // ...
    }, 1000);
  };

  const stop = () => {
    if (intervalRef.current) {
      clearInterval(intervalRef.current);
    }
  };

  return (
    <>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </>
  );
}
```

### Angular parallel

| Angular | React |
|---------|-------|
| `viewChild<ElementRef>('myInput')` | `useRef<HTMLInputElement>(null)` + `ref={inputRef}` |
| `viewChildren<ElementRef>('items')` | Geen direct equivalent (callback refs in loop) |
| Class property (niet in template) | `useRef(initialValue)` |

---

## useMemo & useCallback: Performance Optimalisatie

### useMemo — Cache een berekend resultaat

```tsx
function ProductList({ products, filter }: Props) {
  // Herberekent alleen als products of filter verandert
  const filteredProducts = useMemo(
    () => products.filter(p => p.category === filter),
    [products, filter]
  );

  return <ul>{filteredProducts.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

### useCallback — Cache een functie-referentie

```tsx
function Parent() {
  const [count, setCount] = useState(0);

  // Zonder useCallback: nieuwe functie bij elke render
  // Met useCallback: zelfde referentie zolang dependencies niet veranderen
  const handleClick = useCallback(() => {
    setCount(prev => prev + 1);
  }, []);

  return <ExpensiveChild onClick={handleClick} />;
}
```

### Wanneer gebruiken?

**Goed nieuws**: De React Compiler (zie H16) maakt `useMemo` en `useCallback` grotendeels overbodig. De compiler voegt automatisch memoization toe waar nodig.

**Gebruik ze nog wel als**:
- Je project de React Compiler nog niet gebruikt
- Je een dure berekening hebt (grote arrays sorteren/filteren)
- Je een stabiele referentie nodig hebt voor een useEffect dependency

---

## useReducer: Complexe State

Voor state met meerdere gerelateerde waarden of complexe update-logica.

### Angular parallel: NgRx reducer

```tsx
interface State {
  items: Item[];
  loading: boolean;
  error: string | null;
}

type Action =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: Item[] }
  | { type: 'FETCH_ERROR'; payload: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'FETCH_START':
      return { ...state, loading: true, error: null };
    case 'FETCH_SUCCESS':
      return { ...state, loading: false, items: action.payload };
    case 'FETCH_ERROR':
      return { ...state, loading: false, error: action.payload };
  }
}

function ItemList() {
  const [state, dispatch] = useReducer(reducer, {
    items: [],
    loading: false,
    error: null,
  });

  useEffect(() => {
    dispatch({ type: 'FETCH_START' });
    fetch('/api/items')
      .then(res => res.json())
      .then(items => dispatch({ type: 'FETCH_SUCCESS', payload: items }))
      .catch(err => dispatch({ type: 'FETCH_ERROR', payload: err.message }));
  }, []);

  if (state.loading) return <p>Laden...</p>;
  if (state.error) return <p>Fout: {state.error}</p>;
  return <ul>{state.items.map(i => <li key={i.id}>{i.name}</li>)}</ul>;
}
```

**Herkenning**: Als je NgRx kent, voelt `useReducer` heel vertrouwd. Het is hetzelfde concept maar lokaal in een component.

---

## useContext: Dependency Injection Light

Context is React's antwoord op Angular's DI — maar veel simpeler.

```tsx
// 1. Maak een Context
const ThemeContext = React.createContext<'light' | 'dark'>('light');

// 2. Voorzie een waarde (provider)
function App() {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  return (
    <ThemeContext value={theme}>  {/* React 19: direct, zonder .Provider */}
      <Header />
      <Main />
      <button onClick={() => setTheme(t => t === 'light' ? 'dark' : 'light')}>
        Toggle theme
      </button>
    </ThemeContext>
  );
}

// 3. Consumeer de waarde
function Header() {
  const theme = useContext(ThemeContext);
  return <header className={theme}>My App</header>;
}
```

### Angular DI vs React Context

| Aspect | Angular DI | React Context |
|--------|-----------|---------------|
| Scope | Hierarchisch (module/component) | Hierarchisch (provider tree) |
| Type | Services, values, factories | Elke waarde |
| Update | Service methods | State update in provider |
| Performance | Efficiënt | Alle consumers re-renderen bij elke change |

**Let op**: Context is prima voor waarden die weinig veranderen (theme, locale, auth). Voor frequent veranderende data gebruik je beter Zustand of een andere state library (zie H15).

---

## useId: Unieke IDs

```tsx
function FormField({ label }: { label: string }) {
  const id = useId();  // Genereert unieke ID, consistent tussen server en client

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </div>
  );
}
```

---

## Custom Hooks: Je Eigen Abstracties

Custom hooks zijn het React-equivalent van Angular services — herbruikbare logica extracten.

```tsx
// Custom hook voor window size
function useWindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };
    handleResize();  // Initiële waarde
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return size;
}

// Gebruik
function ResponsiveLayout() {
  const { width } = useWindowSize();
  return width > 768 ? <DesktopLayout /> : <MobileLayout />;
}
```

```tsx
// Custom hook voor localStorage
function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// Gebruik
function Settings() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  // ...
}
```

### Naamconventie

Custom hooks **moeten** beginnen met `use`. Dit is niet alleen conventie — React's linter en compiler gebruiken dit om hooks te herkennen.

---

## Hooks Cheat Sheet

| Hook | Doel | Angular Signals equivalent |
|------|------|--------------------------|
| `useState` | Lokale state | `signal()` |
| `useEffect` | Side effects | `effect()` / `afterNextRender()` |
| `useRef` | DOM ref / mutable value | `viewChild()` / class property |
| `useMemo` | Cache berekening | `computed()` (maar handmatig met deps) |
| `useCallback` | Cache functie | Niet nodig in Angular |
| `useReducer` | Complexe state | `signalStore()` (NgRx SignalStore) |
| `useContext` | Globale waarden lezen | `inject()` |
| `useId` | Unieke IDs | Niet standaard |
| Custom hook | Herbruikbare logica | Service met `inject()` |

> **Key insight**: Angular's `effect()` en `computed()` tracken automatisch hun dependencies. React's `useEffect` en `useMemo` vereisen een **handmatige** dependency array. Dit is een veelvoorkomende bron van bugs in React (vergeten dependencies, stale closures). De React Compiler (H16) lost dit deels op.

> **AI Tip**: Als je AI instrueert, verwijs naar specifieke hooks. Bijvoorbeeld: *"Maak een custom hook useDebounce die een waarde en delay accepteert, en de gedebouncede waarde retourneert met useEffect en useState."*

---

[← Vorige: State & Rendering](./03-state-en-rendering.md) | [Volgende: React 19 Features →](./05-react-19-features.md)
