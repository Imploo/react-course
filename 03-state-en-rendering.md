# 03 — State & De Render Cycle

> In Angular gebruik je `signal()` voor reactieve state. React heeft `useState` — vergelijkbaar, maar met een fundamenteel ander rendering model. Dit is misschien het belangrijkste hoofdstuk.

---

## useState: De Basis van State

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);  // [huidige waarde, setter functie]

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(prev => prev + 1)}>+1 (functioneel)</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### De functionele updater

Als je nieuwe state baseert op de vorige state, gebruik dan de functionele vorm:

```tsx
// ❌ Kan problemen geven bij snelle updates
setCount(count + 1);
setCount(count + 1);  // Beide lezen dezelfde `count` waarde!

// ✅ Altijd correct
setCount(prev => prev + 1);
setCount(prev => prev + 1);  // Tweede leest het resultaat van de eerste
```

---

## Vergelijking met Angular Signals

### Angular

```typescript
@Component({
  template: `
    <p>Count: {{ count() }}</p>
    <button (click)="increment()">+1</button>
  `
})
export class CounterComponent {
  count = signal(0);

  increment() {
    this.count.update(prev => prev + 1);
  }
}
```

### React

```tsx
function Counter() {
  const [count, setCount] = useState(0);
  const increment = () => setCount(prev => prev + 1);

  return (
    <>
      <p>Count: {count}</p>
      <button onClick={increment}>+1</button>
    </>
  );
}
```

### Side-by-side vergelijking

| Actie | Angular `signal()` | React `useState()` |
|-------|-------------------|-------------------|
| Declareren | `count = signal(0)` | `const [count, setCount] = useState(0)` |
| Waarde lezen | `count()` (functie-aanroep) | `count` (directe waarde) |
| Waarde zetten | `count.set(5)` | `setCount(5)` |
| Updaten met functie | `count.update(n => n + 1)` | `setCount(n => n + 1)` |

**Het grote verschil**: Bij Angular update `signal.set()` **alleen de DOM-elementen** die de signal lezen. Bij React triggert `setCount()` een **re-render van de hele component functie**. Zie hoofdstuk 1 voor meer over dit architecturale verschil.

---

## Immutability: De Gouden Regel

React detecteert veranderingen door **referentie-vergelijking** (`===`). Muteer nooit state direct.

### ❌ FOUT: Directe mutatie

```tsx
const [user, setUser] = useState({ name: 'Jan', age: 30 });

// Dit werkt NIET — React ziet geen verandering
user.name = 'Piet';
setUser(user);  // Zelfde referentie → geen re-render
```

### ✅ GOED: Nieuw object maken

```tsx
// Object updaten
setUser({ ...user, name: 'Piet' });

// Of met functionele updater
setUser(prev => ({ ...prev, name: 'Piet' }));
```

### Arrays

```tsx
const [items, setItems] = useState<string[]>(['a', 'b', 'c']);

// Toevoegen
setItems([...items, 'd']);

// Verwijderen
setItems(items.filter(item => item !== 'b'));

// Updaten
setItems(items.map(item => item === 'b' ? 'B' : item));
```

**Angular parallel**: Dit is vergelijkbaar met hoe Angular signals en `OnPush` change detection werken. Als je `signal.set()` aanroept met hetzelfde object (zelfde referentie), detecteert Angular ook geen verandering. Het verschil is dat React **altijd** zo werkt — er is geen alternatief.

---

## De Render Cycle Begrijpen

Dit is cruciaal voor het lezen van React code:

### Wat triggert een re-render?

1. **`setState` wordt aangeroepen** → component re-rendert
2. **Parent re-rendert** → alle children re-renderen (standaard)
3. **Context waarde verandert** → alle consumers re-renderen

### Wat gebeurt er bij een re-render?

```tsx
function MyComponent({ name }: { name: string }) {
  // 1. Hele functie body wordt opnieuw uitgevoerd
  console.log('Rendering!');

  // 2. useState geeft de HUIDIGE state terug (niet de initiële)
  const [count, setCount] = useState(0);

  // 3. Variabelen worden opnieuw aangemaakt
  const greeting = `Hallo ${name}`;

  // 4. Functies worden opnieuw aangemaakt
  const handleClick = () => setCount(prev => prev + 1);

  // 5. JSX wordt opnieuw berekend
  return <p onClick={handleClick}>{greeting}: {count}</p>;
}
```

### Batch Updates

React groepeert state updates automatisch (sinds React 18):

```tsx
function handleClick() {
  setCount(prev => prev + 1);
  setName('Piet');
  setLoading(true);
  // React batcht deze → slechts 1 re-render
}
```

Dit werkt ook in async code (promises, timeouts) — in tegenstelling tot React 17 waar alleen event handlers werden gebatcht.

---

## State Locatie: Waar Hoort State?

Een belangrijk concept in React is **"lifting state up"** — state zo hoog plaatsen als nodig, maar niet hoger.

```tsx
// ❌ State te hoog — hele app re-rendert
function App() {
  const [searchQuery, setSearchQuery] = useState('');
  return (
    <Header />
    <SearchBar query={searchQuery} onChange={setSearchQuery} />
    <Results query={searchQuery} />
    <Footer />  {/* Re-rendert onnodig! */}
  );
}

// ✅ State in een wrapper component
function App() {
  return (
    <Header />
    <SearchSection />  {/* State zit hierin */}
    <Footer />
  );
}

function SearchSection() {
  const [searchQuery, setSearchQuery] = useState('');
  return (
    <>
      <SearchBar query={searchQuery} onChange={setSearchQuery} />
      <Results query={searchQuery} />
    </>
  );
}
```

### Angular parallel

In Angular zou je een service met signals gebruiken die gedeeld wordt via `inject()`. In React "lift" je state naar de dichtstbijzijnde gemeenschappelijke parent.

| Scenario | Angular | React |
|----------|---------|-------|
| Lokale component state | `signal()` | `useState` |
| Computed/derived | `computed()` | Gewone variabele of `useMemo()` |
| Gedeeld tussen siblings | Service met `signal()` + `inject()` | Lift state naar parent |
| Gedeeld in hele app | Root service (`providedIn: 'root'`) | Context API of Zustand |
| Server data | `resource()` / `HttpClient` | TanStack Query (zie H9) |

---

## Derived State (Computed Values)

### Angular

```typescript
// Angular Signals
name = signal('Jan');
greeting = computed(() => `Hallo ${this.name()}`);
```

### React

```tsx
function Greeting({ name }: { name: string }) {
  // Gewoon een variabele — wordt herberekend bij elke render
  const greeting = `Hallo ${name}`;

  // Voor dure berekeningen: useMemo
  const sortedItems = useMemo(
    () => items.sort((a, b) => a.name.localeCompare(b.name)),
    [items]  // Alleen herberekenen als items verandert
  );

  return <p>{greeting}</p>;
}
```

**Key insight**: In React hoef je niet expliciet "computed" te markeren. Elke variabele in een component body is automatisch een derived value — het wordt bij elke render opnieuw berekend.

---

## Formulieren en Controlled Components

### Angular (Signal-based Forms)

```typescript
// Angular: template-driven met model() of signals
@Component({
  template: `
    <form (ngSubmit)="onSubmit()">
      <input [ngModel]="name()" (ngModelChange)="name.set($event)" />
      <input [ngModel]="email()" (ngModelChange)="email.set($event)" />
      <button type="submit">Verstuur</button>
    </form>
  `
})
export class ContactFormComponent {
  name = signal('');
  email = signal('');

  onSubmit() {
    console.log({ name: this.name(), email: this.email() });
  }
}
```

### React (Controlled Components)

```tsx
function ContactForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log({ name, email });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={e => setName(e.target.value)}
        placeholder="Naam"
      />
      <input
        value={email}
        onChange={e => setEmail(e.target.value)}
        placeholder="Email"
      />
      <button type="submit">Verstuur</button>
    </form>
  );
}
```

**Controlled component** = React beheert de waarde via state. Elk keystroke triggert een re-render. Dit is vergelijkbaar met Angular's reactive forms waar de `FormControl` de bron van waarheid is.

### Uncontrolled Components (met useRef)

```tsx
function SimpleForm() {
  const nameRef = useRef<HTMLInputElement>(null);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log(nameRef.current?.value);  // Lees direct uit de DOM
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />
      <button type="submit">Verstuur</button>
    </form>
  );
}
```

---

## Veel Gemaakte Fouten

### 1. State muteren in plaats van vervangen

```tsx
// ❌
const [todos, setTodos] = useState([{ id: 1, text: 'Boodschappen' }]);
todos.push({ id: 2, text: 'Koken' });  // Muteert het array!
setTodos(todos);  // Zelfde referentie → geen update

// ✅
setTodos([...todos, { id: 2, text: 'Koken' }]);
```

### 2. State updaten in de render

```tsx
// ❌ Infinite loop!
function Bad() {
  const [count, setCount] = useState(0);
  setCount(count + 1);  // Triggert re-render → triggert setCount → loop
  return <p>{count}</p>;
}
```

### 3. Stale closures

```tsx
function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      // ❌ count is altijd 0 hier (stale closure)
      setCount(count + 1);

      // ✅ Gebruik functionele updater
      setCount(prev => prev + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);  // Lege dependency array = effect draait 1 keer
}
```

---

## Samenvatting

| Concept | Angular Signals | React |
|---------|----------------|-------|
| Lokale state | `signal(0)` | `useState(0)` |
| State updaten | `.set()` / `.update()` | `setState(newValue)` |
| Computed/derived | `computed(() => ...)` | Gewone variabele of `useMemo()` |
| Mutatie detectie | Referentie check (signal equality) | Altijd referentie check |
| Batch updates | Automatisch (coalesced) | Automatisch (sinds React 18) |
| Forms | Signals + `ngModel` / Reactive Forms | Controlled components + state |
| Two-way binding | `model()` / `[(ngModel)]` | `value={state}` + `onChange={setter}` |
| Rendering | Fine-grained (alleen signal consumers) | Hele component functie re-rendert |

> **AI Tip**: Als je AI vraagt om een formulier te bouwen, specificeer of je controlled components wilt (met `useState` per veld) of een form library (React Hook Form). Voorbeeld: *"Maak een registratieformulier met React Hook Form, met velden voor naam, email en wachtwoord, inclusief validatie."*

---

[← Vorige: JSX, Components & Props](./02-jsx-components-props.md) | [Volgende: Hooks Overzicht →](./04-hooks-overzicht.md)
