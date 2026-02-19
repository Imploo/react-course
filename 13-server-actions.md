# 13 — Server Actions & Formulieren

> In Angular gebruik je formulieren (signals + ngModel of Reactive Forms) + HttpClient voor verwerking. In Next.js gebruik je Server Actions — functies die op de server draaien en direct vanuit de client aangeroepen worden. Geen API routes nodig.

---

## Wat zijn Server Actions?

Server Actions zijn async functies gemarkeerd met `'use server'` die:
- Op de server draaien (niet in de browser)
- Vanuit Client Components aangeroepen kunnen worden
- Direct toegang hebben tot database, file system, secrets
- Automatisch een serialiseerbaar resultaat retourneren

### Angular vergelijking

```
Angular:  Form → Component → Service → HttpClient → API → Server → Database
Next.js:  Form → Server Action → Database  (geen tussenlagen!)
```

---

## Server Actions Definiëren

### Methode 1: In een apart bestand (aanbevolen)

```tsx
// app/actions.ts
'use server';

export async function createConcert(formData: FormData) {
  const name = formData.get('name') as string;
  const venue = formData.get('venue') as string;
  const date = formData.get('date') as string;

  const concert = await db.concerts.create({
    data: { name, venue, date: new Date(date) },
  });

  revalidatePath('/concerts');  // Cache verversen
  redirect(`/concerts/${concert.id}`);  // Doorsturen
}
```

### Methode 2: Inline in een Server Component

```tsx
// app/concerts/new/page.tsx
export default function NewConcertPage() {
  async function createConcert(formData: FormData) {
    'use server';  // Directive in de functie
    const name = formData.get('name') as string;
    await db.concerts.create({ data: { name } });
    revalidatePath('/concerts');
  }

  return (
    <form action={createConcert}>
      <input name="name" required />
      <button type="submit">Aanmaken</button>
    </form>
  );
}
```

---

## Formulieren met Server Actions

### Eenvoudig formulier

```tsx
// app/concerts/new/page.tsx (Server Component)
import { createConcert } from '@/app/actions';

export default function NewConcertPage() {
  return (
    <form action={createConcert}>
      <label htmlFor="name">Naam</label>
      <input id="name" name="name" required />

      <label htmlFor="venue">Locatie</label>
      <input id="venue" name="venue" required />

      <label htmlFor="date">Datum</label>
      <input id="date" name="date" type="date" required />

      <button type="submit">Concert aanmaken</button>
    </form>
  );
}
```

**Progressive enhancement**: Dit formulier werkt zelfs zonder JavaScript. Het form submit via de standaard browser POST request.

---

## useActionState: Loading & Error States

Voor formulieren met feedback heb je een Client Component nodig:

```tsx
// components/concert-form.tsx
'use client';

import { useActionState } from 'react';
import { createConcert } from '@/app/actions';

type State = {
  error?: string;
  success?: boolean;
};

export default function ConcertForm() {
  const [state, formAction, isPending] = useActionState<State, FormData>(
    async (prevState, formData) => {
      const result = await createConcert(formData);
      if (result?.error) return { error: result.error };
      return { success: true };
    },
    {}  // Initiële state
  );

  return (
    <form action={formAction}>
      <input name="name" required disabled={isPending} />
      <input name="venue" required disabled={isPending} />
      <input name="date" type="date" required disabled={isPending} />

      <SubmitButton />

      {state.error && <p className="text-red-500">{state.error}</p>}
      {state.success && <p className="text-green-500">Concert aangemaakt!</p>}
    </form>
  );
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Opslaan...' : 'Concert aanmaken'}
    </button>
  );
}
```

### Server Action met validatie en error handling

```tsx
// app/actions.ts
'use server';

import { z } from 'zod';
import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';

const ConcertSchema = z.object({
  name: z.string().min(1, 'Naam is verplicht'),
  venue: z.string().min(1, 'Locatie is verplicht'),
  date: z.string().refine(d => !isNaN(Date.parse(d)), 'Ongeldige datum'),
});

export async function createConcert(formData: FormData) {
  const parsed = ConcertSchema.safeParse({
    name: formData.get('name'),
    venue: formData.get('venue'),
    date: formData.get('date'),
  });

  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  try {
    await db.concerts.create({
      data: {
        ...parsed.data,
        date: new Date(parsed.data.date),
      },
    });
  } catch {
    return { error: 'Fout bij het opslaan. Probeer het opnieuw.' };
  }

  revalidatePath('/concerts');
  redirect('/concerts');
}
```

---

## Optimistic Updates met useOptimistic

```tsx
'use client';

import { useOptimistic } from 'react';
import { toggleLike } from '@/app/actions';

export function LikeButton({ concertId, isLiked, likes }: Props) {
  const [optimisticLikes, setOptimisticLikes] = useOptimistic(
    { isLiked, count: likes },
    (current, newIsLiked: boolean) => ({
      isLiked: newIsLiked,
      count: newIsLiked ? current.count + 1 : current.count - 1,
    })
  );

  return (
    <form action={async () => {
      setOptimisticLikes(!optimisticLikes.isLiked);  // Meteen UI updaten
      await toggleLike(concertId);                    // Server call
    }}>
      <button type="submit">
        {optimisticLikes.isLiked ? '❤️' : '🤍'} {optimisticLikes.count}
      </button>
    </form>
  );
}
```

---

## Server Actions zonder Formulieren

Server Actions kun je ook aanroepen vanuit event handlers:

```tsx
'use client';

import { deleteConcert } from '@/app/actions';
import { useTransition } from 'react';

export function DeleteButton({ concertId }: { concertId: string }) {
  const [isPending, startTransition] = useTransition();

  return (
    <button
      disabled={isPending}
      onClick={() => {
        if (confirm('Weet je het zeker?')) {
          startTransition(async () => {
            await deleteConcert(concertId);
          });
        }
      }}
    >
      {isPending ? 'Verwijderen...' : 'Verwijderen'}
    </button>
  );
}
```

---

## Revalidatie na Mutaties

Na een Server Action wil je de data verversen:

```tsx
'use server';

import { revalidatePath } from 'next/cache';
import { revalidateTag } from 'next/cache';

export async function updateConcert(id: string, formData: FormData) {
  await db.concerts.update({ where: { id }, data: { ... } });

  // Optie 1: Specifiek pad opnieuw valideren
  revalidatePath('/concerts');
  revalidatePath(`/concerts/${id}`);

  // Optie 2: Cache tag invalideren
  revalidateTag('concerts');

  // Optie 3: Redirect (impliceert ook revalidatie)
  redirect(`/concerts/${id}`);
}
```

---

## Angular Vergelijking

### Angular: Form → Service → HttpClient → API

```typescript
// Angular: signals + service + HttpClient
@Component({
  template: `
    <form (ngSubmit)="onSubmit()">
      <input [ngModel]="name()" (ngModelChange)="name.set($event)" />
      <input [ngModel]="venue()" (ngModelChange)="venue.set($event)" />
      <button [disabled]="isSubmitting()">Opslaan</button>
    </form>
  `
})
export class ConcertFormComponent {
  private concertService = inject(ConcertService);
  private router = inject(Router);

  name = signal('');
  venue = signal('');
  isSubmitting = signal(false);
  errorMessage = signal('');

  onSubmit() {
    this.isSubmitting.set(true);
    this.concertService.create({ name: this.name(), venue: this.venue() })
      .subscribe({
        next: () => this.router.navigate(['/concerts']),
        error: (err) => this.errorMessage.set(err.message),
        complete: () => this.isSubmitting.set(false),
      });
  }
}
```

### Next.js: Form → Server Action → Database

```tsx
// Next.js: Veel korter
'use server';

export async function createConcert(formData: FormData) {
  await db.concerts.create({
    data: {
      name: formData.get('name') as string,
      venue: formData.get('venue') as string,
    },
  });
  revalidatePath('/concerts');
  redirect('/concerts');
}
```

**Het verschil**: Geen Service class, geen `inject()`, geen HttpClient, geen Observable subscription, geen API endpoint, geen CORS configuratie. De Server Action praat direct met de database.

---

## Best Practices

1. **Altijd valideren** — FormData is niet getypt. Gebruik Zod of vergelijkbaar.
2. **Return errors, throw niet** — Gebruik return values voor verwachte fouten.
3. **Revalideer na mutaties** — `revalidatePath` of `revalidateTag`.
4. **Houd actions klein** — Eén actie per bestand of per functie.
5. **Bescherm met auth** — Check authenticatie in elke Server Action.

```tsx
'use server';

export async function deleteConcert(id: string) {
  const session = await getSession();
  if (!session?.user) throw new Error('Niet ingelogd');
  if (session.user.role !== 'admin') throw new Error('Niet geautoriseerd');

  await db.concerts.delete({ where: { id } });
  revalidatePath('/concerts');
}
```

---

## Samenvatting

| Concept | Angular (Signals) | Next.js Server Actions |
|---------|------------------|----------------------|
| Form handling | Signals + ngModel / Reactive Forms | `<form action={serverAction}>` |
| HTTP calls | HttpClient + `inject()` | Direct database in Server Action |
| Loading state | `isSubmitting = signal(false)` | `useActionState` / `useFormStatus` |
| Validatie | Custom validators / class-validator | Zod schema in Server Action |
| Optimistic UI | Handmatig met signals | `useOptimistic` |
| Cache invalidatie | `resource().reload()` / handmatig | `revalidatePath` / `revalidateTag` |
| Progressive enhancement | Niet standaard | Ingebouwd (form werkt zonder JS) |

> **AI Tip**: *"Maak een Server Action voor het aanmaken van een concert. Valideer de input met Zod. Return errors als object, gebruik niet throw. Revalideer '/concerts' na succes en redirect naar de detailpagina. Maak een Client Component formulier met useActionState voor loading en error states."*

---

[← Vorige: Server & Client Components](./12-server-client-components.md) | [Volgende: Data Fetching & Caching →](./14-data-fetching-caching.md)
