# 05 — React 19: Nieuwe Features

> React 19 (december 2024) en 19.2 (oktober 2025) brachten fundamentele veranderingen. Dit hoofdstuk behandelt alles wat nieuw is en wat je moet herkennen in moderne React code.

---

## Overzicht van Nieuwe APIs

| API | Categorie | Wat het doet |
|-----|-----------|-------------|
| `useActionState` | Hook | Form state beheren (pending, errors, results) |
| `useFormStatus` | Hook | Parent form status lezen zonder prop drilling |
| `useOptimistic` | Hook | Optimistische UI updates tijdens async operaties |
| `use()` | API | Promises en Context lezen in render |
| `ref` als prop | Vereenvoudiging | Geen `forwardRef` meer nodig |
| `<Context>` als provider | Vereenvoudiging | Geen `<Context.Provider>` meer |
| `<Activity>` | Component (19.2) | UI zichtbaarheid en prioriteit beheren |
| `useEffectEvent` | Hook (19.2) | Event logica scheiden van Effect dependencies |

---

## useActionState: Formulieren Vereenvoudigd

Dit is de belangrijkste nieuwe hook voor formulierverwerking.

### Voorheen (React 18)

```tsx
function UpdateName() {
  const [name, setName] = useState('');
  const [error, setError] = useState<string | null>(null);
  const [isPending, setIsPending] = useState(false);

  const handleSubmit = async () => {
    setIsPending(true);
    const error = await updateName(name);
    setIsPending(false);
    if (error) setError(error);
  };

  return (
    <form onSubmit={e => { e.preventDefault(); handleSubmit(); }}>
      <input value={name} onChange={e => setName(e.target.value)} />
      <button disabled={isPending}>Opslaan</button>
      {error && <p>{error}</p>}
    </form>
  );
}
```

### Nu (React 19)

```tsx
import { useActionState } from 'react';

function UpdateName() {
  const [error, submitAction, isPending] = useActionState(
    async (previousState: string | null, formData: FormData) => {
      const error = await updateName(formData.get('name') as string);
      return error || null;
    },
    null  // Initiële state
  );

  return (
    <form action={submitAction}>
      <input name="name" />
      <button disabled={isPending}>Opslaan</button>
      {error && <p>{error}</p>}
    </form>
  );
}
```

**Wat valt op?**
- Geen `onSubmit` + `preventDefault` meer — gebruik `action` prop
- Geen handmatige `isPending` state — komt uit de hook
- Het formulier wordt automatisch gereset bij succes
- Werkt met progressive enhancement (formulier submit zonder JS)

### Angular vergelijking

Angular heeft geen direct equivalent. Het dichtstbijzijnde is een reactive form met een submit handler en loading state.

---

## useFormStatus: Status zonder Prop Drilling

```tsx
import { useFormStatus } from 'react-dom';

// Deze component leest automatisch de status van de parent <form>
function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Bezig...' : 'Opslaan'}
    </button>
  );
}

// Gebruik in een form — geen props nodig!
function MyForm() {
  return (
    <form action={submitAction}>
      <input name="email" />
      <SubmitButton />  {/* Weet automatisch of het form bezig is */}
    </form>
  );
}
```

---

## useOptimistic: Directe UI Feedback

Toon de verwachte staat meteen, terwijl de server nog bezig is:

```tsx
import { useOptimistic } from 'react';

function TodoList({ todos, addTodo }: Props) {
  const [optimisticTodos, setOptimisticTodo] = useOptimistic(
    todos,
    (currentTodos, newTodo: string) => [
      ...currentTodos,
      { id: 'temp', text: newTodo, pending: true }
    ]
  );

  const submitAction = async (formData: FormData) => {
    const text = formData.get('text') as string;
    setOptimisticTodo(text);  // Meteen zichtbaar in de UI
    await addTodo(text);      // Server call
    // Na succes: React vervangt optimistic state met echte data
  };

  return (
    <>
      <form action={submitAction}>
        <input name="text" />
        <button type="submit">Toevoegen</button>
      </form>
      <ul>
        {optimisticTodos.map(todo => (
          <li key={todo.id} style={{ opacity: todo.pending ? 0.5 : 1 }}>
            {todo.text}
          </li>
        ))}
      </ul>
    </>
  );
}
```

**Herkenning**: Dit is vergelijkbaar met optimistic updates in NgRx of Apollo Client — maar nu ingebouwd in React.

---

## use(): Promises en Context Lezen

`use()` is geen hook (het hoeft niet de rules of hooks te volgen) maar een nieuwe API die:
- Promises kan lezen (met Suspense integratie)
- Context kan lezen (ook conditioneel!)

### Promises lezen

```tsx
import { use, Suspense } from 'react';

function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  const comments = use(commentsPromise);  // Suspends tot de promise resolved
  return (
    <ul>
      {comments.map(c => <li key={c.id}>{c.text}</li>)}
    </ul>
  );
}

// Parent moet Suspense boundary bieden
function Page() {
  const commentsPromise = fetchComments();  // Start fetch, await NIET

  return (
    <Suspense fallback={<p>Laden...</p>}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}
```

### Context conditioneel lezen

```tsx
function Heading({ children }: { children?: React.ReactNode }) {
  if (!children) return null;  // Early return VOOR use() — dit mag!

  const theme = use(ThemeContext);  // Mag na conditionals (in tegenstelling tot useContext)
  return <h1 style={{ color: theme.color }}>{children}</h1>;
}
```

---

## ref als Prop (Geen forwardRef meer)

### Voorheen (React 18)

```tsx
const MyInput = forwardRef<HTMLInputElement, Props>((props, ref) => {
  return <input ref={ref} {...props} />;
});
```

### Nu (React 19)

```tsx
function MyInput({ placeholder, ref }: { placeholder: string; ref: React.Ref<HTMLInputElement> }) {
  return <input placeholder={placeholder} ref={ref} />;
}

// Gebruik blijft hetzelfde
const inputRef = useRef<HTMLInputElement>(null);
<MyInput ref={inputRef} placeholder="Zoeken..." />
```

`forwardRef` wordt deprecated. `ref` is gewoon een prop.

---

## \<Context\> als Provider

### Voorheen

```tsx
<ThemeContext.Provider value="dark">
  {children}
</ThemeContext.Provider>
```

### Nu (React 19)

```tsx
<ThemeContext value="dark">
  {children}
</ThemeContext>
```

Korter en duidelijker. `<Context.Provider>` wordt deprecated.

---

## Ref Cleanup Functions

Vergelijkbaar met hoe `useEffect` cleanup functies retourneert:

```tsx
<input
  ref={(element) => {
    // Setup: element is beschikbaar
    element?.focus();

    return () => {
      // Cleanup: bij unmount
      console.log('Input removed');
    };
  }}
/>
```

---

## Document Metadata in Components

Geen `Title` service of Helmet meer nodig:

```tsx
function BlogPost({ post }: { post: Post }) {
  return (
    <article>
      <title>{post.title}</title>
      <meta name="description" content={post.summary} />
      <meta name="author" content={post.author} />

      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

React hoisted `<title>`, `<meta>`, en `<link>` tags automatisch naar de `<head>`. Dit is vergelijkbaar met Angular's `Title` en `Meta` services.

---

## React 19.2: Activity & useEffectEvent

### \<Activity\> Component

Beheer de zichtbaarheid en prioriteit van UI secties:

```tsx
import { Activity } from 'react';

function TabContainer({ activeTab }: { activeTab: string }) {
  return (
    <div>
      <Activity mode={activeTab === 'posts' ? 'visible' : 'hidden'}>
        <PostsTab />
      </Activity>
      <Activity mode={activeTab === 'comments' ? 'visible' : 'hidden'}>
        <CommentsTab />
      </Activity>
    </div>
  );
}
```

**Wat doet het?**
- `'visible'`: Component is actief, effects draaien normaal
- `'hidden'`: Effects worden opgeruimd, updates krijgen lagere prioriteit
- **State blijft behouden** — wanneer je teruggaat naar 'visible', is alles er nog

**Herkenning**: Dit is vergelijkbaar met Angular's `*ngIf` maar dan zonder de component te destroyen en opnieuw te creëren.

### useEffectEvent

Scheid "event" logica van Effect dependencies:

```tsx
function ChatRoom({ roomId, theme }: Props) {
  // useEffectEvent: de functie leest altijd de LAATSTE theme waarde
  // maar veranderingen in theme triggeren NIET een nieuwe Effect-run
  const onConnected = useEffectEvent(() => {
    showNotification(`Connected to ${roomId}!`, theme);
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on('connected', onConnected);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);  // Alleen roomId triggert reconnect, niet theme
}
```

---

## Resource Preloading APIs

Nieuwe APIs voor het optimaliseren van resource loading:

```tsx
import { prefetchDNS, preconnect, preload, preinit } from 'react-dom';

function MyComponent() {
  preinit('https://cdn.example.com/script.js', { as: 'script' });
  preload('https://cdn.example.com/font.woff', { as: 'font' });
  preconnect('https://api.example.com');
  prefetchDNS('https://analytics.example.com');
}
```

---

## React Foundation & Performance Tools

### React Foundation (Oktober 2025)

Bij React Conf 2025 werd de **React Foundation** aangekondigd — een nieuwe governance-structuur die toezicht houdt op de richting van het React project. Dit betekent dat React niet langer alleen door Meta wordt aangestuurd.

### React Performance Tracks (React 19.2)

React 19.2 introduceert **custom Chrome DevTools tracks** die scheduler-prioriteiten en component render-timing tonen. Dit is vergelijkbaar met Angular's profiler maar dan geïntegreerd in de Chrome DevTools Performance tab.

Je kunt hiermee zien:
- Welke components renderen en hoe lang ze duren
- Scheduler-prioriteiten (urgent vs deferred updates)
- Waar je app tijd besteedt tijdens renders

---

## Samenvatting: Wat Moet Je Herkennen?

| Wanneer je dit ziet... | Dan weet je... |
|------------------------|----------------|
| `useActionState(fn, initial)` | Form handling met pending/error state |
| `useFormStatus()` | Child component leest parent form status |
| `useOptimistic(state, updater)` | Optimistische UI update pattern |
| `use(promise)` | Promise resolven met Suspense |
| `use(SomeContext)` | Context lezen (conditioneel OK) |
| `ref` als gewone prop | React 19+ — geen forwardRef nodig |
| `<Context value={...}>` | React 19+ provider syntax |
| `<Activity mode="hidden">` | React 19.2 — verborgen maar behouden |
| `useEffectEvent(fn)` | React 19.2 — event handler los van Effect deps |

> **AI Tip**: Als je AI instrueert voor formulieren, vraag specifiek om de React 19 patterns: *"Gebruik useActionState voor het formulier, met een Server Action voor de submit. Toon loading state met useFormStatus in de submit button."*

---

[← Vorige: Hooks Overzicht](./04-hooks-overzicht.md) | [Volgende: Component Patterns →](./06-component-patterns.md)
