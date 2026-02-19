# 12 — Server Components & Client Components

> Dit is misschien het meest paradigma-veranderende concept in modern React. Server Components draaien op de server en sturen geen JavaScript naar de client. Client Components draaien in de browser. Het begrijpen van deze grens is essentieel.

---

## Het Grote Plaatje

```
┌─────────────────────────────────────────┐
│                SERVER                     │
│                                           │
│  Server Components (standaard)            │
│  ┌─────────────────────────────────┐     │
│  │ • async/await in render          │     │
│  │ • Direct database access         │     │
│  │ • Geen JS naar de client         │     │
│  │ • Geen useState/useEffect        │     │
│  │ • Geen event handlers            │     │
│  └─────────────────────────────────┘     │
│                  │                         │
│          props / children                  │
│                  ▼                         │
│  Client Components ('use client')         │
│  ┌─────────────────────────────────┐     │
│  │ • useState, useEffect            │     │
│  │ • onClick, onChange              │     │
│  │ • Browser APIs                   │     │
│  │ • JavaScript in de bundle        │     │
│  └─────────────────────────────────┘     │
│                                           │
└─────────────────────────────────────────┘
```

---

## Server Components (Standaard)

In Next.js App Router zijn **alle components standaard Server Components**. Je hoeft niets speciaals te doen.

```tsx
// app/concerts/page.tsx — Dit is een Server Component
// Geen 'use client', geen speciale directive

export default async function ConcertsPage() {
  // Direct database query — geen API endpoint nodig!
  const concerts = await db.concerts.findMany({
    orderBy: { date: 'desc' },
  });

  // Of een externe API aanroepen
  const response = await fetch('https://api.example.com/concerts');
  const data = await response.json();

  return (
    <div>
      <h1>Concerts</h1>
      <ul>
        {concerts.map(concert => (
          <li key={concert.id}>
            <h2>{concert.name}</h2>
            <p>{concert.venue} — {concert.date.toLocaleDateString('nl-NL')}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Wat Server Components NIET kunnen

```tsx
// ❌ Dit werkt NIET in een Server Component
export default function BrokenComponent() {
  const [count, setCount] = useState(0);        // ❌ Geen state
  useEffect(() => { ... }, []);                  // ❌ Geen effects
  return <button onClick={() => ...}>Click</button>; // ❌ Geen event handlers
}
```

### Wat Server Components WEL kunnen

```tsx
// ✅ Dit werkt in een Server Component
import fs from 'node:fs';              // ✅ Node.js modules
import { db } from '@/lib/database';    // ✅ Direct database access

export default async function Page() {
  const data = await db.query('...');   // ✅ Async data fetching
  const file = fs.readFileSync('...');  // ✅ Bestandssysteem lezen
  const secret = process.env.API_KEY;   // ✅ Secrets veilig gebruiken

  return <div>{data.title}</div>;       // ✅ JSX retourneren
}
```

---

## Client Components

Voeg `'use client'` toe bovenaan het bestand als je interactiviteit nodig hebt:

```tsx
// components/concert-filter.tsx
'use client';

import { useState } from 'react';

export default function ConcertFilter({ venues }: { venues: string[] }) {
  const [selectedVenue, setSelectedVenue] = useState<string | null>(null);

  return (
    <div>
      <select onChange={e => setSelectedVenue(e.target.value)}>
        <option value="">Alle locaties</option>
        {venues.map(v => <option key={v} value={v}>{v}</option>)}
      </select>
    </div>
  );
}
```

### De 'use client' Boundary

`'use client'` markeert een **grens**. Alles wat dit bestand importeert, wordt onderdeel van de client bundle:

```
Server Component (page.tsx)
  └── Client Component ('use client') ← GRENS
       ├── useStateHook ← client
       ├── EventHandlers ← client
       └── Geïmporteerde modules ← client bundle
```

---

## Compositie: Server + Client Samenwerken

### Pattern 1: Server Component als parent, Client als child

```tsx
// app/concerts/page.tsx (Server Component)
import ConcertFilter from '@/components/concert-filter';

export default async function ConcertsPage() {
  const concerts = await db.concerts.findMany();
  const venues = [...new Set(concerts.map(c => c.venue))];

  return (
    <div>
      <h1>Concerts</h1>
      {/* Client Component voor interactiviteit */}
      <ConcertFilter venues={venues} />
      {/* Server-gerenderde lijst */}
      <ConcertList concerts={concerts} />
    </div>
  );
}
```

### Pattern 2: Server Content in Client Wrapper (Children Pattern)

```tsx
// components/expandable.tsx (Client Component)
'use client';

import { useState } from 'react';

export function Expandable({ title, children }: {
  title: string;
  children: React.ReactNode;
}) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>{title}</button>
      {isOpen && children}  {/* children kan Server Component content zijn! */}
    </div>
  );
}
```

```tsx
// app/concerts/[id]/page.tsx (Server Component)
import { Expandable } from '@/components/expandable';

export default async function ConcertDetail({ params }: Props) {
  const { id } = await params;
  const concert = await db.concerts.findUnique({ where: { id } });
  const reviews = await db.reviews.findMany({ where: { concertId: id } });

  return (
    <div>
      <h1>{concert.name}</h1>

      {/* Client wrapper, maar de INHOUD is server-gerenderd */}
      <Expandable title="Reviews tonen">
        <ul>
          {reviews.map(r => (
            <li key={r.id}>{r.text} — {r.author}</li>
          ))}
        </ul>
      </Expandable>
    </div>
  );
}
```

**Key insight**: Geef Server Component output door als `children` aan Client Components. Zo krijg je interactiviteit zonder de data-fetching naar de client te verplaatsen.

---

## Wanneer Server vs Client?

| Scenario | Server Component | Client Component |
|----------|:---:|:---:|
| Data fetching (database, API) | ✅ | |
| Gevoelige data (API keys, tokens) | ✅ | |
| Statische content | ✅ | |
| SEO-kritieke content | ✅ | |
| Zware dependencies (markdown parsers, etc.) | ✅ | |
| Event handlers (onClick, onChange) | | ✅ |
| State (useState, useReducer) | | ✅ |
| Effects (useEffect) | | ✅ |
| Browser APIs (localStorage, window) | | ✅ |
| Custom hooks met state/effects | | ✅ |
| Formulieren met interactie | | ✅ |

### Vuistregel

> **Start altijd met Server Components. Voeg `'use client'` alleen toe als het nodig is. Houd de boundary zo diep mogelijk.**

```
✅ GOED                          ❌ SLECHT
Page (Server)                    Page (Client) ← Hele pagina is client!
├── Header (Server)              ├── Header
├── FilterBar (Client) ← hier   ├── FilterBar
├── ConcertList (Server)         ├── ConcertList
└── Footer (Server)              └── Footer
```

---

## Angular Vergelijking

Angular heeft geen equivalent van Server Components — alle Angular components draaien in de browser (tenzij je Angular Universal gebruikt voor SSR, maar dan worden ze ALSNOG als JavaScript naar de client gestuurd).

| Angular | Next.js Server Component | Next.js Client Component |
|---------|-------------------------|--------------------------|
| Alle components | - | Meest vergelijkbaar |
| Service met HttpClient | Direct database/API access | - |
| Angular Universal SSR | Standaard rendering | - |
| Template binding | JSX met async data | JSX met state |
| ngOnInit + subscribe | `async function` + `await` | `useEffect` + `useState` |

---

## Veelgemaakte Fouten

### 1. 'use client' te hoog plaatsen

```tsx
// ❌ FOUT: hele pagina is nu een Client Component
'use client';

export default function ConcertsPage() {
  // Nu kun je geen async data fetching meer doen...
}
```

### 2. Proberen hooks te gebruiken in Server Components

```tsx
// ❌ FOUT: useState werkt niet in Server Components
export default function Page() {
  const [filter, setFilter] = useState('');  // Runtime error!
}
```

### 3. Niet-serialiseerbare props doorgeven

```tsx
// ❌ FOUT: functies zijn niet serialiseerbaar
// Server Component
<ClientComponent onSubmit={async () => { ... }} />

// ✅ GOED: gebruik Server Actions (zie H13)
<ClientComponent action={submitForm} />  // Server Action referentie is OK
```

### 4. Server-only code importeren in Client Components

```tsx
// ❌ FOUT: database library in client bundle
'use client';
import { db } from '@/lib/database';  // Dit bevat secrets!
```

**Bescherming**: Gebruik het `server-only` package:

```tsx
// lib/database.ts
import 'server-only';  // Gooit error als geïmporteerd in Client Component
import { PrismaClient } from '@prisma/client';
export const db = new PrismaClient();
```

---

## Context in Server Components

Server Components kunnen geen `useContext` gebruiken. De oplossing:

```tsx
// providers.tsx (Client Component)
'use client';

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <ThemeProvider>
      <AuthProvider>
        {children}
      </AuthProvider>
    </ThemeProvider>
  );
}
```

```tsx
// app/layout.tsx (Server Component)
import { Providers } from './providers';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <Providers>
          {children}  {/* Server Components kunnen kinderen zijn van Client providers */}
        </Providers>
      </body>
    </html>
  );
}
```

---

## Beveiligingswaarschuwing

In december 2025 werden twee **kritieke beveiligingslekken** ontdekt in React Server Components:

1. **Unauthenticated Remote Code Execution** — een aanvaller kon willekeurige code uitvoeren op de server
2. **Denial of Service + broncode-exposure** — ontdekt tijdens onderzoek naar het eerste lek

Beide zijn gepatcht in React **19.0.1**, **19.1.2**, en **19.2.1**.

> **Belangrijk**: Als je Server Components gebruikt, zorg dat je op een gepatchte versie draait. Check je `react` en `react-dom` versies.

---

## Samenvatting

| Concept | Server Component | Client Component |
|---------|:---:|:---:|
| Directive | Geen (standaard) | `'use client'` |
| Kan async/await | ✅ | ❌ (niet in render) |
| Kan state/effects | ❌ | ✅ |
| In client bundle | ❌ | ✅ |
| Kan database/secrets | ✅ | ❌ |
| Kan children renderen | ✅ | ✅ |
| Kan event handlers | ❌ | ✅ |

> **AI Tip**: Wees expliciet over de component boundary: *"Maak de ConcertsPage als Server Component die data ophaalt uit de database. Maak een apart Client Component ConcertFilter voor het filteren. Geef de gefilterde data als props door."*

---

[← Vorige: Next.js Fundamentals](./11-nextjs-fundamentals.md) | [Volgende: Server Actions →](./13-server-actions.md)
