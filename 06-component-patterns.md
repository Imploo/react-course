# 06 — Component Patterns & Compositie

> Angular leunt zwaar op inheritance, services en DI. React draait om compositie. Dit hoofdstuk laat de belangrijkste component-patronen zien die je in React-code tegenkomt.

---

## Compositie boven Inheritance

React heeft geen component-inheritance. In plaats daarvan componeer je kleine, gerichte components.

### Angular (inheritance)

```typescript
export class BaseList<T> {
  items: T[] = [];
  loading = false;
  abstract fetchItems(): Observable<T[]>;
}

@Component({ ... })
export class UserListComponent extends BaseList<User> {
  fetchItems() { return this.userService.getUsers(); }
}
```

### React (compositie)

```tsx
function List<T>({ items, renderItem, loading }: {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  loading: boolean;
}) {
  if (loading) return <p>Laden...</p>;
  return <ul>{items.map(renderItem)}</ul>;
}

function UserList() {
  const { data: users, isLoading } = useQuery({ queryKey: ['users'], queryFn: fetchUsers });
  return (
    <List
      items={users ?? []}
      loading={isLoading}
      renderItem={user => <li key={user.id}>{user.name}</li>}
    />
  );
}
```

---

## Pattern 1: Container / Presentational

Scheiding van data-logica en weergave.

```tsx
// Container: haalt data op en beheert state
function ConcertListContainer() {
  const { data: concerts, isLoading, error } = useQuery({
    queryKey: ['concerts'],
    queryFn: fetchConcerts,
  });

  if (isLoading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  return <ConcertList concerts={concerts!} />;
}

// Presentational: puur weergave, geen side effects
function ConcertList({ concerts }: { concerts: Concert[] }) {
  return (
    <ul className="concert-list">
      {concerts.map(concert => (
        <ConcertCard key={concert.id} concert={concert} />
      ))}
    </ul>
  );
}
```

**Angular parallel**: Dit lijkt op smart/dumb components — een pattern dat ook in Angular populair is.

---

## Pattern 2: Compound Components

Components die samenwerken en impliciet state delen via Context.

### Voorbeeld: Tabs component

```tsx
const TabsContext = React.createContext<{
  activeTab: string;
  setActiveTab: (tab: string) => void;
} | null>(null);

function Tabs({ defaultTab, children }: { defaultTab: string; children: React.ReactNode }) {
  const [activeTab, setActiveTab] = useState(defaultTab);
  return (
    <TabsContext value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext>
  );
}

function TabList({ children }: { children: React.ReactNode }) {
  return <div className="tab-list" role="tablist">{children}</div>;
}

function Tab({ value, children }: { value: string; children: React.ReactNode }) {
  const ctx = use(TabsContext)!;
  return (
    <button
      role="tab"
      className={ctx.activeTab === value ? 'active' : ''}
      onClick={() => ctx.setActiveTab(value)}
    >
      {children}
    </button>
  );
}

function TabPanel({ value, children }: { value: string; children: React.ReactNode }) {
  const ctx = use(TabsContext)!;
  if (ctx.activeTab !== value) return null;
  return <div role="tabpanel">{children}</div>;
}

// Gebruik — mooi declaratief:
<Tabs defaultTab="info">
  <TabList>
    <Tab value="info">Info</Tab>
    <Tab value="reviews">Reviews</Tab>
  </TabList>
  <TabPanel value="info">
    <ConcertInfo concert={concert} />
  </TabPanel>
  <TabPanel value="reviews">
    <Reviews concertId={concert.id} />
  </TabPanel>
</Tabs>
```

**Herkenning**: Dit pattern zie je veel in UI libraries zoals Radix UI, Headless UI, en Shadcn/UI.

---

## Pattern 3: Render Props

Een functie als prop die bepaalt wat gerenderd wordt.

```tsx
interface MouseTrackerProps {
  render: (position: { x: number; y: number }) => React.ReactNode;
}

function MouseTracker({ render }: MouseTrackerProps) {
  const [pos, setPos] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handler = (e: MouseEvent) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handler);
    return () => window.removeEventListener('mousemove', handler);
  }, []);

  return <>{render(pos)}</>;
}

// Gebruik:
<MouseTracker render={({ x, y }) => (
  <p>Muis op: {x}, {y}</p>
)} />
```

**Moderne variant**: Dit pattern is grotendeels vervangen door custom hooks. Dezelfde logica als hook:

```tsx
function useMousePosition() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const handler = (e: MouseEvent) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handler);
    return () => window.removeEventListener('mousemove', handler);
  }, []);
  return pos;
}

function MyComponent() {
  const { x, y } = useMousePosition();
  return <p>Muis op: {x}, {y}</p>;
}
```

---

## Pattern 4: Higher-Order Components (HOC)

Een functie die een component accepteert en een verbeterde component retourneert.

```tsx
function withAuth<P extends object>(Component: React.ComponentType<P>) {
  return function AuthenticatedComponent(props: P) {
    const { user, isLoading } = useAuth();

    if (isLoading) return <LoadingSpinner />;
    if (!user) return <Navigate to="/login" />;

    return <Component {...props} />;
  };
}

// Gebruik:
const ProtectedDashboard = withAuth(Dashboard);
```

**Status**: HOCs zijn een ouder pattern. In moderne React worden ze meestal vervangen door:
- Custom hooks (voor logica)
- Wrapper components (voor layout/auth)
- Context (voor gedeelde data)

Je zult ze nog tegenkomen in oudere codebases.

---

## Pattern 5: Composition met children en slots

```tsx
// Layout component met named slots
function PageLayout({
  header,
  sidebar,
  children,
  footer,
}: {
  header: React.ReactNode;
  sidebar?: React.ReactNode;
  children: React.ReactNode;
  footer?: React.ReactNode;
}) {
  return (
    <div className="page">
      <header>{header}</header>
      <div className="content">
        {sidebar && <aside>{sidebar}</aside>}
        <main>{children}</main>
      </div>
      {footer && <footer>{footer}</footer>}
    </div>
  );
}

// Gebruik:
<PageLayout
  header={<Navigation />}
  sidebar={<FilterPanel />}
  footer={<Copyright />}
>
  <ConcertList concerts={concerts} />
</PageLayout>
```

### Angular vergelijking

| Angular | React |
|---------|-------|
| `<ng-content>` | `children` prop |
| `<ng-content select="[header]">` | Named props (`header`, `sidebar`, etc.) |
| `<ng-template>` + `*ngTemplateOutlet` | Render prop of functie als prop |
| Directive | Custom hook of wrapper component |

---

## Pattern 6: Provider Pattern

Combinatie van Context + state voor globale features:

```tsx
// auth-provider.tsx
interface AuthContextType {
  user: User | null;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => void;
  isLoading: boolean;
}

const AuthContext = React.createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // Check stored session
    checkSession().then(setUser).finally(() => setIsLoading(false));
  }, []);

  const login = async (credentials: Credentials) => {
    const user = await apiLogin(credentials);
    setUser(user);
  };

  const logout = () => {
    apiLogout();
    setUser(null);
  };

  return (
    <AuthContext value={{ user, login, logout, isLoading }}>
      {children}
    </AuthContext>
  );
}

// Custom hook voor type-safe gebruik
export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
}

// Setup in root
function App() {
  return (
    <AuthProvider>
      <ThemeProvider>
        <Router />
      </ThemeProvider>
    </AuthProvider>
  );
}
```

**Herkenning**: Dit is het React-equivalent van Angular's root-level services met `providedIn: 'root'`.

---

## Error Boundaries

De enige plek waar je nog class components ziet in modern React:

```tsx
class ErrorBoundary extends React.Component<
  { children: React.ReactNode; fallback: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error('Error caught:', error, info);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}

// Gebruik:
<ErrorBoundary fallback={<p>Er ging iets mis.</p>}>
  <MyComponent />
</ErrorBoundary>
```

**In Next.js**: Gebruik `error.tsx` bestanden — die fungeren als automatische error boundaries.

---

## Wanneer Welk Pattern?

| Situatie | Pattern |
|----------|---------|
| Herbruikbare logica (data, events) | Custom Hook |
| Gedeelde UI layout | Compositie met children/slots |
| Gerelateerde components die samenwerken | Compound Components |
| Globale app-state (auth, theme) | Provider Pattern |
| Component wrapper met logica | Wrapper Component (of HOC in legacy) |
| Foutafhandeling | Error Boundary |

> **AI Tip**: Als je AI vraagt om een complex component te bouwen, specificeer het pattern: *"Maak een Accordion component met het compound component pattern. Gebruik Context voor gedeelde state. Exporteer Accordion, AccordionItem, AccordionTrigger en AccordionContent."*

---

[← Vorige: React 19 Features](./05-react-19-features.md) | [Volgende: Styling in React →](./07-styling.md)
