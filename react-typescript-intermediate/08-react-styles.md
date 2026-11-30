# Module 08: React styles

## Learning objectives

- Choose global, co-located, and CSS module styles in a Vite app
- Type-safe `className` composition and design tokens
- Use `React.CSSProperties` for dynamic inline styles when appropriate

---

## 8.1 Global vs co-located CSS

- **`src/index.css`** — resets, typography, CSS variables for the app
- **`Component.css` next to `Component.tsx`** — styles scoped by convention; import in the component

```tsx
import './Card.css';

export function Card({ children }: { children: React.ReactNode }) {
  return <section className="card">{children}</section>;
}
```

---

## 8.2 CSS modules (typed classes)

In Vite, name files `*.module.css`:

```css
/* Card.module.css */
.root {
  border-radius: 8px;
  padding: 1rem;
}

.root[data-variant='primary'] {
  border: 2px solid var(--accent);
}
```

```tsx
import styles from './Card.module.css';

type CardProps = {
  variant?: 'primary' | 'default';
  children: React.ReactNode;
};

export function Card({ variant = 'default', children }: CardProps) {
  return (
    <section
      className={styles.root}
      data-variant={variant === 'primary' ? 'primary' : undefined}
    >
      {children}
    </section>
  );
}
```

TypeScript resolves `styles.root` as a string export. Autocomplete depends on the bundler’s module typings (`*.module.css`).

---

## 8.3 Tokens with TypeScript

Keep allowed variants in TS; map to classes:

```ts
const variants = {
  primary: styles.primary,
  ghost: styles.ghost,
} as const;

type Variant = keyof typeof variants;

function Button({ variant }: { variant: Variant }) {
  return <button className={variants[variant]} type="button" />;
}
```

Mirror design tokens in **CSS variables** on `:root` and reference them in module files.

---

## 8.4 Conditional `className`

```tsx
function cn(...parts: (string | false | undefined)[]) {
  return parts.filter(Boolean).join(' ');
}

<button className={cn(styles.btn, isActive && styles.active)} type="button" />
```

For larger apps, a small `cn` helper or `clsx` keeps markup readable.

---

## 8.5 Inline styles

Use when values are truly dynamic (charts, drag position):

```tsx
const style: React.CSSProperties = {
  width: `${pct}%`,
  opacity: disabled ? 0.5 : 1,
};

<div style={style} />
```

Prefer classes for static design; inline styles do not use pseudo-classes or media queries.

---

## 8.6 Accessibility and styles

Pair visual state with semantics: `aria-current`, `aria-pressed`, `role="alert"`. Do not rely on color alone—use class + text.

---

## 8.7 Exercise

1. Convert a global `.card` rule to `Card.module.css` and import it.
2. Add `Variant` tokens (`primary` | `ghost`) with `as const` + CSS module classes.
3. Style a list row with a CSS variable `--row-accent` set on `:root` or a parent.

---

## Checkpoint

1. How do CSS modules reduce classname collisions?
2. When are inline styles a better fit than classes?
3. Why tie `variant` props to `keyof typeof` a class map?