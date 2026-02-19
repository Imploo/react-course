# 02 — JSX, Components & Props

> Angular heeft HTML templates met directives. React heeft JSX — JavaScript dat eruitziet als HTML.
> Dit hoofdstuk laat zien hoe React's template-systeem werkt en hoe het zich verhoudt tot Angular.

---

## JSX: JavaScript XML

JSX is geen HTML. Het is een syntax-extensie voor JavaScript die wordt gecompileerd naar functie-aanroepen.

```tsx
// Dit schrijf je:
const element = <h1 className="title">Hallo wereld</h1>;

// Dit wordt gecompileerd naar:
const element = React.createElement('h1', { className: 'title' }, 'Hallo wereld');
```

### JSX vs Angular Templates

| Concept | Angular Template | JSX (React) |
|---------|-----------------|-------------|
| **Bestanden** | `.html` apart van `.ts` | Alles in één `.tsx` bestand |
| **Conditionals** | `*ngIf` / `@if` | `{condition && <El />}` of ternary |
| **Loops** | `*ngFor` / `@for` | `{array.map(item => <El />)}` |
| **Event binding** | `(click)="handler()"` | `onClick={handler}` |
| **Property binding** | `[value]="name"` | `value={name}` |
| **Class binding** | `[class.active]="isActive"` | `className={isActive ? 'active' : ''}` |
| **String interpolatie** | `{{ value }}` | `{value}` |
| **Two-way binding** | `model()` / `[(ngModel)]` | Bestaat niet — `value` + `onChange` props |

---

## Conditionals: Geen Directives, Gewoon JavaScript

### Angular

```html
<!-- Angular control flow -->
@if (isLoggedIn()) {
  <p>Welkom, {{ user().name }}!</p>
} @else {
  <p>Log in alsjeblieft.</p>
}
```

### React

```tsx
function Greeting({ isLoggedIn, user }: Props) {
  // Optie 1: Ternary operator
  return isLoggedIn
    ? <p>Welkom, {user.name}!</p>
    : <p>Log in alsjeblieft.</p>;

  // Optie 2: Short-circuit (alleen tonen als true)
  return (
    <div>
      {isLoggedIn && <p>Welkom, {user.name}!</p>}
      {!isLoggedIn && <p>Log in alsjeblieft.</p>}
    </div>
  );

  // Optie 3: Early return
  if (!isLoggedIn) return <p>Log in alsjeblieft.</p>;
  return <p>Welkom, {user.name}!</p>;
}
```

---

## Loops: Array.map in plaats van *ngFor

### Angular

```html
<ul>
  @for (concert of concerts(); track concert.id) {
    <li>{{ concert.name }}</li>
  }
</ul>
```

### React

```tsx
function ConcertList({ concerts }: { concerts: Concert[] }) {
  return (
    <ul>
      {concerts.map(concert => (
        <li key={concert.id}>{concert.name}</li>
      ))}
    </ul>
  );
}
```

**Let op `key`**: React vereist een unieke `key` prop op elk element in een lijst. Dit is vergelijkbaar met Angular's `trackBy` — het helpt React om te bepalen welke items zijn toegevoegd, verwijderd of verplaatst.

---

## Function Components

In modern React zijn components gewoon functies:

```typescript
// Angular component (modern signals)
@Component({
  selector: 'app-concert-card',
  template: `
    <div class="card">
      <h2>{{ concert().name }}</h2>
      <p>{{ concert().date | date }}</p>
    </div>
  `,
  styles: [`
    .card { border: 1px solid #ccc; padding: 16px; }
  `]
})
export class ConcertCardComponent {
  concert = input.required<Concert>();  // Signal input
}
```

```tsx
// React function component
interface ConcertCardProps {
  concert: Concert;
}

function ConcertCard({ concert }: ConcertCardProps) {
  return (
    <div className="card">
      <h2>{concert.name}</h2>
      <p>{new Date(concert.date).toLocaleDateString()}</p>
    </div>
  );
}

export default ConcertCard;
```

### Key verschillen

1. **Geen decorator** — het is gewoon een functie
2. **Geen selector** — je importeert en gebruikt de functie direct: `<ConcertCard concert={c} />`
3. **Props in plaats van `input()`** — parameters komen binnen als een object (destructured)
4. **Geen aparte template** — JSX zit in de functie
5. **Geen pipes** — gebruik JavaScript functies direct
6. **Props zijn directe waarden** — geen `.()` aanroep nodig zoals bij signal inputs

---

## Props: De `input()` van React

Props zijn hoe data van parent naar child stroomt. Ze zijn **read-only** — net als Angular's `input()` signals.

```tsx
// Definieer props met een TypeScript interface
interface UserProfileProps {
  name: string;
  email: string;
  isAdmin?: boolean;  // Optionele prop
  onLogout: () => void;  // Callback prop (vergelijkbaar met output())
}

function UserProfile({ name, email, isAdmin = false, onLogout }: UserProfileProps) {
  return (
    <div>
      <h2>{name} {isAdmin && '(Admin)'}</h2>
      <p>{email}</p>
      <button onClick={onLogout}>Uitloggen</button>
    </div>
  );
}

// Gebruik:
<UserProfile
  name="Jan"
  email="jan@example.com"
  isAdmin={true}
  onLogout={() => console.log('logged out')}
/>
```

### Angular `input()` vs React Props

| Aspect | Angular `input()` | React Props |
|--------|-------------------|-------------|
| Declaratie | `name = input<string>()` | `{ name }: { name: string }` |
| Required | `name = input.required<string>()` | `name: string` (TypeScript enforced) |
| Optioneel met default | `name = input('default')` | `name = 'default'` in destructuring |
| Lezen | `this.name()` (functie-aanroep) | `name` (directe waarde) |
| Read-only | Ja, altijd | Ja, altijd |

### `output()` vs Callback Props

Angular gebruikt `output()` (of het oudere `@Output` + `EventEmitter`). React gebruikt gewoon callback functies als props:

```typescript
// Angular (modern)
@Component({ template: '<button (click)="onClick.emit()">Click</button>' })
export class MyButton {
  onClick = output<void>();  // Signal-based output
}
```

```tsx
// React
function MyButton({ onClick }: { onClick: () => void }) {
  return <button onClick={onClick}>Click</button>;
}
```

Geen `output()`, geen `EventEmitter`. Gewoon een functie als prop.

### Two-way binding: `model()` vs value + onChange

Angular heeft `model()` voor two-way binding. React lost dit op met een value prop + onChange callback:

```typescript
// Angular: model() voor two-way binding
@Component({
  template: `<input [value]="value()" (input)="value.set($event.target.value)" />`
})
export class MyInput {
  value = model<string>('');  // Two-way bindable signal
}
// Parent: <app-my-input [(value)]="name" />
```

```tsx
// React: value + onChange (explicit one-way data flow)
function MyInput({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return <input value={value} onChange={e => onChange(e.target.value)} />;
}
// Parent: <MyInput value={name} onChange={setName} />
```

**Key insight**: Angular's `model()` maakt two-way binding elegant met signals. React dwingt je om de data flow expliciet te maken — de parent bepaalt altijd de waarde. Dit voelt omslachtiger, maar maakt de data flow voorspelbaar.

---

## Children: De ng-content van React

Angular heeft `<ng-content>` voor content projection. React heeft `children`:

### Angular

```html
<!-- parent-component.html -->
<app-card>
  <h2>Titel</h2>
  <p>Inhoud hier</p>
</app-card>

<!-- card.component.html -->
<div class="card">
  <ng-content></ng-content>
</div>
```

### React

```tsx
function Card({ children }: { children: React.ReactNode }) {
  return <div className="card">{children}</div>;
}

// Gebruik:
<Card>
  <h2>Titel</h2>
  <p>Inhoud hier</p>
</Card>
```

### Named Slots (Multi-slot Content Projection)

Angular:
```html
<ng-content select="[header]"></ng-content>
<ng-content select="[body]"></ng-content>
```

React:
```tsx
function Card({ header, body }: { header: React.ReactNode; body: React.ReactNode }) {
  return (
    <div className="card">
      <div className="card-header">{header}</div>
      <div className="card-body">{body}</div>
    </div>
  );
}

<Card
  header={<h2>Titel</h2>}
  body={<p>Inhoud</p>}
/>
```

React lost named slots op met gewone props die `ReactNode` accepteren — geen speciale syntax nodig.

---

## Fragments: Meerdere Elementen Retourneren

JSX vereist één root element. Gebruik een Fragment als je geen wrapper-div wilt:

```tsx
// Met Fragment shorthand
function UserInfo({ user }: { user: User }) {
  return (
    <>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </>
  );
}

// Met expliciet Fragment (nodig als je een key wilt)
{users.map(user => (
  <React.Fragment key={user.id}>
    <dt>{user.name}</dt>
    <dd>{user.email}</dd>
  </React.Fragment>
))}
```

Dit is vergelijkbaar met Angular's `<ng-container>`.

---

## JSX Valkuilen voor Angular Developers

### 1. `className` in plaats van `class`
```tsx
<div className="container">  {/* NIET class="container" */}
```

### 2. `htmlFor` in plaats van `for`
```tsx
<label htmlFor="email">Email</label>  {/* NIET for="email" */}
```

### 3. Style is een object, geen string
```tsx
// Angular: style="color: red; font-size: 16px"
// React:
<div style={{ color: 'red', fontSize: '16px' }}>  {/* camelCase! */}
```

### 4. Alle tags moeten gesloten worden
```tsx
<img src="photo.jpg" />   {/* Self-closing verplicht */}
<br />                      {/* Niet <br> */}
<input type="text" />       {/* Niet <input type="text"> */}
```

### 5. Boolean attributen
```tsx
<button disabled={true}>   {/* Of gewoon: */}
<button disabled>          {/* Shorthand */}
```

---

## Samenvatting

| Angular | React | Notitie |
|---------|-------|---------|
| `@Component` class | Function component | Geen decorators nodig |
| `.html` template | JSX in de functie | Alles in één bestand |
| `input<T>()` / `input.required<T>()` | Props (object parameter) | Destructured in functie signature |
| `output<T>()` | Callback props | Gewoon functies |
| `model<T>()` (two-way) | `value` + `onChange` props | Explicit one-way data flow |
| `<ng-content>` | `children` prop | Automatisch beschikbaar |
| `@if` / `@else` | `&&`, ternary, early return | Gewoon JavaScript |
| `@for` | `.map()` | Met verplichte `key` |
| `<ng-container>` | `<>...</>` (Fragment) | Geen DOM element |
| Pipes (`| date`) | Gewone functies | `formatDate(value)` |
| `[class.active]="x"` | `className={x ? 'active' : ''}` | Of gebruik `clsx` library |

> **AI Tip**: Wanneer je AI vraagt om een React component te maken, beschrijf de props die het moet accepteren en wat het moet renderen. Bijvoorbeeld: *"Maak een ConcertCard component dat een concert object accepteert met name, date en venue, en een onClick callback. Toon de data in een card layout."*

---

[← Vorige: Mindset Shift](./01-mindset-shift.md) | [Volgende: State & Rendering →](./03-state-en-rendering.md)
