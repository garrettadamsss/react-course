# Module 02: React components

## Learning objectives

- Type props for function components without `React.FC`
- Pass and type `children` and optional callbacks
- Reuse native element props with `ComponentProps`

---

## 2.1 Function components and props

```tsx
type GreetingProps = {
  name: string;
  emphasis?: boolean;
};

export function Greeting({ name, emphasis = false }: GreetingProps) {
  return (
    <p className={emphasis ? 'font-bold' : undefined}>
      Hello, {name}
    </p>
  );
}
```

Prefer plain functions with a props type. Annotate return type only when a library needs it.

---

## 2.2 `children` and slots

| Type | When |
|------|------|
| `React.ReactNode` | Almost all `children` (text, elements, fragments, arrays) |
| `React.ReactElement` | You require a single element (e.g. icon slot) |

```tsx
type CardProps = {
  title: string;
  children: React.ReactNode;
  footer?: React.ReactNode;
};

export function Card({ title, children, footer }: CardProps) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children}</div>
      {footer}
    </section>
  );
}
```

---

## 2.3 Extending HTML elements

```tsx
type ButtonProps = React.ComponentProps<'button'> & {
  variant?: 'primary' | 'secondary';
  isLoading?: boolean;
};

export function Button({
  variant = 'primary',
  isLoading,
  disabled,
  children,
  ...rest
}: ButtonProps) {
  return (
    <button
      type="button"
      className={variant}
      disabled={disabled || isLoading}
      {...rest}
    >
      {isLoading ? '…' : children}
    </button>
  );
}
```

Spread `...rest` **after** your defaults so callers can override when appropriate.

---

## 2.4 Composition over configuration

Build UIs from small components instead of huge prop bags:

```tsx
<Card title="Team">
  <UserList users={users} />
</Card>
```

Export components from feature folders; keep props types next to the component (`Button.props.ts` or inline `type`).

---

## 2.5 Exercise

1. Create `Card` with `title`, `children`, optional `footer`.
2. Create `Button` extending `button` with `variant` and `isLoading`.
3. Fix a props error where a required callback is missing—read the `IntrinsicAttributes` error message.

---

## Checkpoint

1. Why avoid `React.FC` for new code?
2. When is `ReactElement` stricter than `ReactNode`?
3. What does `ComponentProps<'input'>` give you?