# Module 01: JSX

## Learning objectives

- Write valid JSX in `.tsx` files and know what the compiler emits
- Use expressions, fragments, and lists safely with TypeScript
- Model UI states as unions and narrow them in markup

---

## 1.1 JSX is syntax for `React.createElement`

```tsx
const el = <h1 className="title">Hello</h1>;
// roughly: createElement('h1', { className: 'title' }, 'Hello')
```

Rules you use every day:

- One root per return (or use a **fragment** `<>...</>`)
- Use `className` and `htmlFor`, not `class` / `for`
- Close all tags; self-close void elements (`<img />`, `<input />`)

---

## 1.2 Embedding expressions

Anything in `{ }` must be a valid JavaScript expression:

```tsx
const count = 3;
return <p>Items: {count}</p>;

return (
  <ul>
    {items.map((item) => (
      <li key={item.id}>{item.label}</li>
    ))}
  </ul>
);
```

`key` must be stable and unique among siblings—use an id, not array index, when items can reorder.

---

## 1.3 Narrowing and conditional UI

Treat loading / error / success as a **discriminated union** so TypeScript knows which fields exist:

```tsx
type ViewState =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'success'; items: string[] };

function Panel({ state }: { state: ViewState }) {
  if (state.status === 'loading') return <p>Loading…</p>;
  if (state.status === 'error') return <p role="alert">{state.message}</p>;
  return (
    <ul>
      {state.items.map((name) => (
        <li key={name}>{name}</li>
      ))}
    </ul>
  );
}
```

In JSX, `condition && <Node />` and ternaries are fine; avoid nested ternaries in large trees—use early returns or small child components.

---

## 1.4 Fragments and optional content

```tsx
return (
  <>
    <header>Title</header>
    <main>{children}</main>
  </>
);

{showBadge ? <span className="badge">New</span> : null}
```

`null`, `undefined`, and `false` render nothing.

---

## 1.5 Type-only imports in `.tsx`

With `verbatimModuleSyntax`, separate types from values:

```ts
import type { User } from './types';
import { formatName } from './utils';
```

---

## 1.6 Exercise

1. Add a `Panel` with a `ViewState` union and three branches (loading, error, success).
2. Render a list from state; fix a deliberate `items[0].name` access under `noUncheckedIndexedAccess` using optional chaining or a guard.
3. Replace one `any` in a map callback with a proper item type.

---

## Checkpoint

1. Why must `key` live on the outermost element in a `.map()`?
2. What happens when you render `{0}` vs `{false}`?
3. How does checking `state.status` help TypeScript inside that branch?