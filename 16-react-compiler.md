# 16 — De React Compiler

> React's performance optimalisatie was altijd handmatig: `useMemo`, `useCallback`, `React.memo`. De React Compiler (v1.0, oktober 2025) automatiseert dit volledig. Dit is een game-changer.

---

## Wat Doet de React Compiler?

De React Compiler is een **build-time tool** (Babel plugin) die automatisch memoization toevoegt aan je React code.

### Het Probleem (voor de compiler)

```tsx
function ConcertList({ concerts, onSelect }: Props) {
  // Bij ELKE render:
  const sorted = concerts.sort((a, b) => a.date - b.date);     // Dure berekening
  const handleClick = (id: string) => onSelect(id);             // Nieuwe functie

  return sorted.map(c => (
    <ConcertCard
      key={c.id}
      concert={c}
      onClick={() => handleClick(c.id)}  // Nieuwe functie → child re-rendert
    />
  ));
}
```

### De Handmatige Oplossing (zonder compiler)

```tsx
function ConcertList({ concerts, onSelect }: Props) {
  const sorted = useMemo(
    () => concerts.sort((a, b) => a.date - b.date),
    [concerts]
  );

  const handleClick = useCallback(
    (id: string) => onSelect(id),
    [onSelect]
  );

  return sorted.map(c => (
    <MemoizedConcertCard
      key={c.id}
      concert={c}
      onClick={() => handleClick(c.id)}
    />
  ));
}

const MemoizedConcertCard = React.memo(ConcertCard);
```

### Met de React Compiler

```tsx
// Gewoon schrijven. De compiler doet de rest.
function ConcertList({ concerts, onSelect }: Props) {
  const sorted = concerts.sort((a, b) => a.date - b.date);

  return sorted.map(c => (
    <ConcertCard
      key={c.id}
      concert={c}
      onClick={() => onSelect(c.id)}
    />
  ));
}
```

De compiler analyseert de code en voegt automatisch de juiste memoization toe — **preciezer dan je het handmatig zou doen**.

---

## Hoe Het Werkt

1. **Analyse**: De compiler zet je code om naar een High-Level Intermediate Representation (HIR)
2. **Data-flow analyse**: Bepaalt welke waarden van welke inputs afhangen
3. **Memoization**: Voegt granulaire caching toe, inclusief na conditional returns
4. **Validatie**: Checkt of je code de Rules of React volgt

### Resultaat bij Meta

- **Initial loads**: tot 12% sneller
- **Sommige interacties**: tot 2.5x sneller
- **Geheugengebruik**: neutraal (geen toename)

---

## Setup

### In een nieuw project

```bash
# Next.js (vanaf 15.3.1)
npx create-next-app@latest  # Kies React Compiler optie

# Vite
npm create vite@latest  # Template met compiler optie

# Expo (SDK 54+)
# Standaard ingeschakeld
```

### In een bestaand project

```bash
npm install --save-dev --save-exact babel-plugin-react-compiler@latest
```

```js
// babel.config.js
module.exports = {
  plugins: ['babel-plugin-react-compiler'],
};
```

```ts
// next.config.ts (Next.js)
const nextConfig = {
  experimental: {
    reactCompiler: true,
  },
};
```

---

## Impact op Je Code

### Wat je NIET meer hoeft te doen

```tsx
// ❌ Niet meer nodig (compiler doet het)
const memoizedValue = useMemo(() => expensiveCalc(a, b), [a, b]);
const memoizedFn = useCallback(() => doSomething(x), [x]);
const MemoizedComponent = React.memo(MyComponent);
```

### Wat je WEL nog moet doen

```tsx
// ✅ Nog steeds nodig — compiler vervangt deze NIET
const [state, setState] = useState(initial);        // State management
const ref = useRef(null);                            // DOM refs
useEffect(() => { ... }, [deps]);                    // Side effects
const value = useContext(MyContext);                  // Context
const [state, dispatch] = useReducer(reducer, init); // Complex state
```

### Bestaande memoization

Bestaande `useMemo`, `useCallback`, en `React.memo` worden niet gebroken. De compiler herkent ze en optimaliseert er omheen. Je hoeft ze niet te verwijderen.

---

## Rules of React

De compiler valideert dat je code de "Rules of React" volgt:

### 1. Componenten en hooks moeten puur zijn

```tsx
// ❌ FOUT: Side effect in render
function Bad() {
  document.title = 'Updated';  // Side effect!
  return <div />;
}

// ✅ GOED: Side effects in useEffect
function Good() {
  useEffect(() => {
    document.title = 'Updated';
  }, []);
  return <div />;
}
```

### 2. Geen mutatie van props of state

```tsx
// ❌ FOUT: Props muteren
function Bad({ items }: { items: Item[] }) {
  items.push(newItem);  // Muteert de prop!
  return <List items={items} />;
}

// ✅ GOED: Nieuw array maken
function Good({ items }: { items: Item[] }) {
  const allItems = [...items, newItem];
  return <List items={allItems} />;
}
```

### 3. Hooks op top-level, vaste volgorde

```tsx
// ❌ FOUT
if (condition) {
  const [x, setX] = useState(0);
}

// ✅ GOED
const [x, setX] = useState(0);
```

---

## ESLint Integratie

De compiler komt met ESLint rules:

```bash
npm install --save-dev eslint-plugin-react-compiler
```

```js
// eslint.config.js
import reactCompiler from 'eslint-plugin-react-compiler';

export default [
  {
    plugins: { 'react-compiler': reactCompiler },
    rules: {
      'react-compiler/react-compiler': 'error',
    },
  },
];
```

Dit geeft je compile-time warnings als je code de Rules of React schendt.

---

## Angular Vergelijking

| Concept | Angular | React (zonder compiler) | React (met compiler) |
|---------|---------|------------------------|---------------------|
| Change detection | Zone.js / Signals | Re-render alles | Re-render alles |
| Optimalisatie | `OnPush` / `computed()` | `useMemo` / `useCallback` / `React.memo` | **Automatisch** |
| Build-time optimalisatie | AOT compilation | Geen | React Compiler |
| Purity vereiste | Niet strikt | Aanbevolen | **Verplicht** |

De React Compiler is conceptueel vergelijkbaar met Angular's AOT compiler — het analyseert je code bij build-time en genereert geoptimaliseerde output.

---

## Samenvatting

| Aspect | Detail |
|--------|--------|
| **Wat** | Automatische memoization via build-time analyse |
| **Wanneer** | Stabiel sinds oktober 2025 (v1.0) |
| **Setup** | Babel plugin + optioneel ESLint plugin |
| **Impact** | `useMemo`, `useCallback`, `React.memo` grotendeels overbodig |
| **Vereiste** | Code moet de Rules of React volgen (purity, no mutation) |
| **Bestaande code** | Backward compatible — hoeft niets te verwijderen |

> **AI Tip**: *"Dit project gebruikt de React Compiler. Gebruik GEEN useMemo, useCallback of React.memo tenzij het absoluut noodzakelijk is. De compiler handelt memoization automatisch af. Zorg ervoor dat alle components en hooks puur zijn."*

---

[← Vorige: State Management](./15-state-management.md) | [Volgende: AI-Driven Development →](./17-ai-driven-development.md)
