# 07 — Styling in React

> Angular heeft component-scoped styles ingebouwd via ViewEncapsulation. React heeft geen standaard styling-oplossing — je kiest zelf. Dit hoofdstuk laat de populairste opties zien.

---

## Overzicht van Styling Opties

| Methode | Scoping | Runtime | Populair in |
|---------|---------|---------|-------------|
| **CSS Modules** | Per bestand (hash) | Geen | Next.js, Vite |
| **Tailwind CSS** | Utility classes | Geen | Overal — veruit het populairst |
| **CSS-in-JS** (styled-components, Emotion) | Per component | Ja (runtime) | Legacy/bestaande projecten |
| **Inline styles** | Per element | Geen | Snelle prototypes |
| **Globale CSS** | Geen scoping | Geen | Eenvoudige projecten |

---

## Angular's Styling Model

In Angular krijg je automatisch scoped styles:

```typescript
@Component({
  selector: 'app-card',
  template: `<div class="card"><ng-content></ng-content></div>`,
  styles: [`
    .card {
      border: 1px solid #ccc;
      padding: 16px;
      border-radius: 8px;
    }
  `],
  encapsulation: ViewEncapsulation.Emulated  // Default
})
```

React heeft dit **niet** ingebouwd. Hier zijn de alternatieven:

---

## CSS Modules

De meest "Angular-achtige" aanpak — automatische scoping via unieke classnames.

```css
/* ConcertCard.module.css */
.card {
  border: 1px solid #ccc;
  padding: 16px;
  border-radius: 8px;
}

.title {
  font-size: 1.5rem;
  font-weight: bold;
}

.active {
  border-color: blue;
}
```

```tsx
// ConcertCard.tsx
import styles from './ConcertCard.module.css';

function ConcertCard({ concert, isActive }: Props) {
  return (
    <div className={`${styles.card} ${isActive ? styles.active : ''}`}>
      <h2 className={styles.title}>{concert.name}</h2>
    </div>
  );
}
```

**Hoe het werkt**: De build tool (Vite, Next.js) genereert unieke classnames zoals `ConcertCard_card_x7k2j`. Geen conflicten met andere bestanden.

### clsx / classnames helper

Voor complexe class combinaties:

```tsx
import clsx from 'clsx';

<div className={clsx(
  styles.card,
  isActive && styles.active,
  size === 'large' && styles.large
)} />
```

---

## Tailwind CSS (De Standaard in 2026)

Tailwind is veruit de populairste styling-methode in het React ecosysteem. Je schrijft utility classes direct in JSX.

```tsx
function ConcertCard({ concert, isActive }: Props) {
  return (
    <div className={clsx(
      'border rounded-lg p-4 transition-colors',
      isActive ? 'border-blue-500 bg-blue-50' : 'border-gray-200'
    )}>
      <h2 className="text-xl font-bold mb-2">{concert.name}</h2>
      <p className="text-gray-600">{concert.venue}</p>
      <span className="inline-block mt-2 px-3 py-1 bg-green-100 text-green-800 rounded-full text-sm">
        {concert.date}
      </span>
    </div>
  );
}
```

### Tailwind setup met Next.js

```bash
npx create-next-app@latest  # Tailwind is een optie bij setup
```

### Tailwind + `cn()` helper (shadcn/ui conventie)

```tsx
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

// De standaard utility functie in shadcn/ui projecten
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Gebruik:
<button className={cn(
  'px-4 py-2 rounded font-medium',
  variant === 'primary' && 'bg-blue-500 text-white',
  variant === 'secondary' && 'bg-gray-200 text-gray-800',
  disabled && 'opacity-50 cursor-not-allowed'
)}>
```

### Tailwind voor Angular developers

| Angular styles | Tailwind equivalent |
|----------------|-------------------|
| `padding: 16px` | `p-4` |
| `margin-bottom: 8px` | `mb-2` |
| `display: flex; gap: 16px` | `flex gap-4` |
| `font-size: 1.5rem; font-weight: bold` | `text-xl font-bold` |
| `@media (min-width: 768px)` | `md:` prefix (`md:flex`, `md:text-lg`) |
| `:hover` | `hover:` prefix (`hover:bg-blue-600`) |
| `transition` | `transition-colors`, `transition-all` |

---

## CSS-in-JS (styled-components / Emotion)

Nog steeds te vinden in bestaande projecten, maar minder populair dan vroeger.

```tsx
import styled from 'styled-components';

const Card = styled.div<{ $active: boolean }>`
  border: 1px solid ${props => props.$active ? 'blue' : '#ccc'};
  padding: 16px;
  border-radius: 8px;

  &:hover {
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  }
`;

const Title = styled.h2`
  font-size: 1.5rem;
  font-weight: bold;
`;

function ConcertCard({ concert, isActive }: Props) {
  return (
    <Card $active={isActive}>
      <Title>{concert.name}</Title>
    </Card>
  );
}
```

**Nadelen**: Runtime overhead, niet compatibel met React Server Components (tenzij je speciale configuratie gebruikt).

---

## Inline Styles

Soms handig voor dynamische waarden:

```tsx
function ProgressBar({ percentage }: { percentage: number }) {
  return (
    <div style={{ width: '100%', backgroundColor: '#eee', borderRadius: 4 }}>
      <div style={{
        width: `${percentage}%`,
        height: 8,
        backgroundColor: percentage > 80 ? 'green' : 'orange',
        borderRadius: 4,
        transition: 'width 0.3s ease',
      }} />
    </div>
  );
}
```

**Let op**: Inline styles in React zijn objecten met camelCase properties, niet strings.

---

## shadcn/ui: De Populairste Component Library

shadcn/ui is geen npm package maar een verzameling kopieerbare components gebouwd op Radix UI + Tailwind CSS. Je kopieert de broncode in je project en past het aan.

```bash
npx shadcn@latest init
npx shadcn@latest add button card dialog
```

```tsx
import { Button } from '@/components/ui/button';
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';

function ConcertCard({ concert }: Props) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>{concert.name}</CardTitle>
      </CardHeader>
      <CardContent>
        <p>{concert.venue}</p>
        <Button variant="outline" size="sm">Details</Button>
      </CardContent>
    </Card>
  );
}
```

**Angular parallel**: shadcn/ui is vergelijkbaar met Angular Material maar dan volledig customizable — je bezit de broncode.

---

## Vergelijking: Wat Moet Je Kiezen?

| Scenario | Aanbeveling |
|----------|-------------|
| Nieuw project | **Tailwind CSS** + shadcn/ui |
| Bestaand project met CSS Modules | CSS Modules is prima |
| Bestaand project met styled-components | Niet migreren tenzij nodig |
| Server Components (Next.js) | Tailwind of CSS Modules (geen runtime CSS-in-JS) |
| Dynamische styles | Tailwind classes + `cn()` helper |

> **AI Tip**: Bij het instrueren van AI voor styling, specificeer welke aanpak: *"Gebruik Tailwind CSS classes voor alle styling. Gebruik de cn() utility voor conditionele classes. Volg de shadcn/ui conventies voor component structuur."*

---

[← Vorige: Component Patterns](./06-component-patterns.md) | [Volgende: React Router v7 →](./08-react-router.md)
