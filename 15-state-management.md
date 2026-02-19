# 15 — State Management Ecosysteem

> Angular heeft een duidelijk state management verhaal: services met signals, of NgRx SignalStore voor complexe apps. React heeft een ecosysteem van opties. Dit hoofdstuk helpt je kiezen.

---

## Soorten State

Eerst: niet alle state is gelijk.

| Type state | Beschrijving | Angular (Signals) | React |
|-----------|-------------|------------------|-------|
| **UI state** | Open/dicht, tabs, modals | `signal(false)` | `useState` |
| **Form state** | Formulier waarden | Signals + ngModel / Reactive Forms | `useState` / React Hook Form |
| **Server state** | Data van de server | `resource()` / HttpClient | TanStack Query |
| **Global state** | Gedeeld door hele app | Service met `signal()` + `inject()` | Context / Zustand |
| **URL state** | Params, search params | ActivatedRoute + `toSignal()` | Router hooks |

**Belangrijk inzicht**: Het grootste deel van wat je in Angular met services en signals doet, is in React opgelost door **TanStack Query** (server state) en **URL state** (router). Wat overblijft voor een state management library is alleen echte **client-side global state**.

---

## Context API: React's Ingebouwde Oplossing

### Wanneer Context

- Theme (light/dark)
- Taal/locale
- Authenticatie status
- Waarden die weinig veranderen

### Setup

```tsx
// context/theme-context.tsx
'use client';

import { createContext, useContext, useState } from 'react';

type Theme = 'light' | 'dark';

const ThemeContext = createContext<{
  theme: Theme;
  toggleTheme: () => void;
} | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light');
  const toggleTheme = () => setTheme(t => t === 'light' ? 'dark' : 'light');

  return (
    <ThemeContext value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme moet binnen ThemeProvider gebruikt worden');
  return context;
}
```

### Probleem: Onnodige Re-renders

```tsx
// ❌ PROBLEEM: ALLE consumers re-renderen als IETS in de context verandert
const AppContext = createContext({
  user: null,
  theme: 'light',
  notifications: [],
  setUser: () => {},
  setTheme: () => {},
  // ...alles in één context
});
```

**Oplossing**: Splits contexts op of gebruik een state library.

---

## Zustand: De Populairste Keuze

Zustand is minimalistisch, type-safe, en werkt buiten React's component tree (geen Provider nodig).

### Waarom Zustand populair is

- Geen Provider/wrapper nodig
- Geen boilerplate
- Selectieve re-renders (alleen als je slice verandert)
- Werkt met Server Components (geen Context nodig)
- Klein (< 1KB)

### Setup

```tsx
// stores/cart-store.ts
import { create } from 'zustand';

interface CartItem {
  id: string;
  name: string;
  quantity: number;
  price: number;
}

interface CartStore {
  items: CartItem[];
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clearCart: () => void;
  totalPrice: () => number;
}

export const useCartStore = create<CartStore>((set, get) => ({
  items: [],

  addItem: (item) => set((state) => {
    const existing = state.items.find(i => i.id === item.id);
    if (existing) {
      return {
        items: state.items.map(i =>
          i.id === item.id ? { ...i, quantity: i.quantity + 1 } : i
        ),
      };
    }
    return { items: [...state.items, { ...item, quantity: 1 }] };
  }),

  removeItem: (id) => set((state) => ({
    items: state.items.filter(i => i.id !== id),
  })),

  updateQuantity: (id, quantity) => set((state) => ({
    items: state.items.map(i => i.id === id ? { ...i, quantity } : i),
  })),

  clearCart: () => set({ items: [] }),

  totalPrice: () => {
    return get().items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  },
}));
```

### Gebruik

```tsx
'use client';

import { useCartStore } from '@/stores/cart-store';

function CartIcon() {
  // Selectieve subscription — re-rendert ALLEEN als items.length verandert
  const itemCount = useCartStore(state => state.items.length);
  return <span>🛒 {itemCount}</span>;
}

function CartTotal() {
  const totalPrice = useCartStore(state => state.totalPrice());
  return <span>Totaal: €{totalPrice.toFixed(2)}</span>;
}

function AddToCartButton({ concert }: { concert: Concert }) {
  const addItem = useCartStore(state => state.addItem);

  return (
    <button onClick={() => addItem({
      id: concert.id,
      name: concert.name,
      price: concert.price,
    })}>
      In winkelwagen
    </button>
  );
}
```

### Met Persistence (localStorage)

```tsx
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

export const useCartStore = create<CartStore>()(
  persist(
    (set, get) => ({
      items: [],
      // ... actions
    }),
    {
      name: 'cart-storage',  // localStorage key
    }
  )
);
```

---

## Angular Vergelijking: Service met Signals → Zustand

### Angular Service (met Signals)

```typescript
@Injectable({ providedIn: 'root' })
export class CartService {
  private items = signal<CartItem[]>([]);

  // Computed signals — vergelijkbaar met Zustand selectors
  allItems = this.items.asReadonly();
  itemCount = computed(() => this.items().length);
  totalPrice = computed(() =>
    this.items().reduce((sum, item) => sum + item.price * item.quantity, 0)
  );

  addItem(item: CartItem) {
    this.items.update(current => [...current, item]);
  }

  removeItem(id: string) {
    this.items.update(current => current.filter(i => i.id !== id));
  }
}

// Gebruik in component:
export class CartIconComponent {
  private cart = inject(CartService);
  count = this.cart.itemCount;  // Signal — automatisch reactive
}
```

### Zustand Equivalent

```tsx
export const useCartStore = create<CartStore>((set, get) => ({
  items: [],
  addItem: (item) => set((state) => ({
    items: [...state.items, item],
  })),
  removeItem: (id) => set((state) => ({
    items: state.items.filter(i => i.id !== id),
  })),
  totalPrice: () =>
    get().items.reduce((sum, item) => sum + item.price * item.quantity, 0),
}));

// Gebruik in component:
function CartIcon() {
  const count = useCartStore(state => state.items.length);  // Selector — selective re-render
  return <span>{count}</span>;
}
```

### Side-by-side

| Aspect | Angular Service + Signals | Zustand |
|--------|--------------------------|---------|
| Declaratie | `@Injectable` class + `signal()` | `create()` functie |
| Derived values | `computed()` | Selector in `useCartStore(s => ...)` |
| Updates | `signal.update(fn)` | `set(state => ...)` |
| Toegang | `inject(CartService)` | `useCartStore()` hook |
| Scope | DI hiërarchie | Globaal (geen Provider) |
| Fine-grained | Ja (signal granulariteit) | Ja (selector granulariteit) |

**Key insight**: Angular signals en Zustand selectors bereiken hetzelfde doel — **selectieve re-rendering**. In Angular tracked de signal automatisch welke template-expressies het gebruiken. In Zustand geef je een selector functie mee die bepaalt wanneer het component re-rendert.

---

## Jotai: Atomic State

Jotai werkt met "atomen" — individuele stukjes state die onafhankelijk zijn:

```tsx
import { atom, useAtom } from 'jotai';

// Atomen (buiten components)
const countAtom = atom(0);
const doubleCountAtom = atom((get) => get(countAtom) * 2);  // Derived

// In component
function Counter() {
  const [count, setCount] = useAtom(countAtom);
  const [doubleCount] = useAtom(doubleCountAtom);

  return (
    <div>
      <p>Count: {count}, Double: {doubleCount}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
}
```

**Angular parallel**: Jotai atomen zijn het dichtst bij Angular Signals van alle React state libraries. Vergelijk:
- `atom(0)` ≈ `signal(0)`
- `atom((get) => get(countAtom) * 2)` ≈ `computed(() => count() * 2)`
- `useAtom(countAtom)` ≈ signal lezen en schrijven in een component

---

## Wanneer Wat Gebruiken?

```
Heb je state management nodig?
├── Nee, data komt van de server → TanStack Query (zie H9)
├── Nee, data zit in de URL → Router state (useSearchParams)
├── Ja, maar alleen lokaal → useState / useReducer
├── Ja, gedeeld door paar componenten → Lift state up
├── Ja, gedeeld door hele app
│   ├── Weinig changes (theme, auth) → Context API
│   ├── Complexe logica, veel updates → Zustand
│   └── Veel kleine onafhankelijke waarden → Jotai
└── Ja, heel complex met time-travel debug → Redux Toolkit (zeldzaam)
```

### Vergelijkingstabel

| Library | Filosofie | Boilerplate | Vergelijkbaar met (Angular) |
|---------|-----------|-------------|----------------------------|
| Context API | Ingebouwd, simpel | Laag | `inject()` + eenvoudige service |
| **Zustand** | Store-based, minimaal | Zeer laag | Service + `signal()` + `computed()` |
| Jotai | Atomic, bottom-up | Zeer laag | Losse `signal()`s en `computed()`s |
| Redux Toolkit | Flux architecture | Gemiddeld | NgRx SignalStore |

---

## Practical Pattern: Zustand + TanStack Query

In de praktijk combineer je server state (TanStack Query) met client state (Zustand):

```tsx
// Server state — TanStack Query
const { data: concerts } = useQuery({
  queryKey: ['concerts'],
  queryFn: fetchConcerts,
});

// Client state — Zustand
const { filter, sortBy, setFilter, setSortBy } = useFilterStore();

// Combineren
const filteredConcerts = useMemo(() => {
  if (!concerts) return [];
  return concerts
    .filter(c => !filter || c.venue === filter)
    .sort((a, b) => a[sortBy].localeCompare(b[sortBy]));
}, [concerts, filter, sortBy]);
```

---

## Samenvatting

| Concept | Angular (Signals) | React |
|---------|------------------|-------|
| Global state | Service + `signal()` + `inject()` | Zustand / Context |
| Reactive primitieven | `signal()` / `computed()` | Jotai atoms |
| Complex state | NgRx SignalStore | Redux Toolkit (zeldzaam) |
| Server state | `resource()` / HttpClient | TanStack Query |
| Form state | Signals + ngModel / Reactive Forms | React Hook Form |
| URL state | ActivatedRoute + `toSignal()` | Router hooks |

> **AI Tip**: *"Gebruik Zustand voor de winkelwagen state. Maak een useCartStore met items, addItem, removeItem en totalPrice. Persist naar localStorage. Gebruik TanStack Query voor het ophalen van de productcatalogus."*

---

[← Vorige: Data Fetching & Caching](./14-data-fetching-caching.md) | [Volgende: De React Compiler →](./16-react-compiler.md)
