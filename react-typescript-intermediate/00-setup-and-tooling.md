# Module 00: Setup, tooling, and strict TypeScript

> One-time project setup. Then follow [Module 01: JSX](./01-jsx.md) onward in the [course README](./README.md).

## Learning objectives

- Configure a React + TypeScript project so the compiler and IDE reinforce good habits
- Understand which `@types/*` packages you need and what they provide
- Interpret common TS errors in `.tsx` files without reaching for `any`

---

## 00.1 Why strict mode matters for React

React apps accumulate **implicit `any`** when:

- Event handlers use untyped `e`
- API responses are assumed shapes
- Context defaults are `{}`
- Third-party props are spread without validation

With `"strict": true`, TypeScript forces you to handle `null`, unused locals, and implicit coercion. React’s types (`strictNullChecks` especially) align with runtime reality: `useRef(null)` starts as `null`; `find` returns `undefined`; hooks’ setters accept `undefined` only when the state type allows it.

**Minimum `compilerOptions` for this course:**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "noEmit": true,
    "verbatimModuleSyntax": true
  },
  "include": ["src"]
}
```

`noUncheckedIndexedAccess` is opinionated but excellent for list/table UIs: every `arr[i]` is `T | undefined`, matching reality.

---

## 00.2 Project layout (feature-first)

```
src/
  app/                 # root providers, router shell
  features/
    activity-feed/     # capstone feature grows here
      components/
      hooks/
      types.ts
      reducer.ts
  shared/
    ui/
    api/
    types/
  main.tsx
```

Keep **domain types** next to the feature (`types.ts`). Share only what two or more features need under `shared/types`.

---

## 00.3 ESLint + TypeScript

Use `@typescript-eslint` with type-aware rules (requires `parserOptions.project`):

- `@typescript-eslint/no-floating-promises` — async `onClick` handlers you forgot to await
- `@typescript-eslint/no-misused-promises` — passing async functions where sync handlers are expected
- `react-hooks/rules-of-hooks` and `react-hooks/exhaustive-deps`

`exhaustive-deps` is not a substitute for thinking, but it catches many stale-closure bugs that TypeScript alone will not see.

---

## 00.4 `verbatimModuleSyntax` and type-only imports

With `verbatimModuleSyntax: true`, split value and type imports:

```ts
import type { User } from './types';
import { fetchUser } from './api';
```

This keeps bundles clean and makes “types erased at compile time” explicit—important when you mistakenly import a type as a value in runtime code.

---

## 00.5 How React types ship

- `react` — includes JSX namespace, hooks, component types
- `@types/react` — if not bundled (older setups); Vite template uses package's own types
- `@types/react-dom` — DOM renderer typings

`define` components as functions returning `React.ReactElement | null` (inferred); rarely annotate return type unless you need a constraint.

---

## 00.6 Reading errors in `.tsx`

Common patterns:

| Error | Likely cause |
|-------|----------------|
| `Type 'X' is not assignable to type 'IntrinsicAttributes & ...'` | Wrong props or missing required prop |
| `Object is possibly 'null'` | Ref or DOM node not guarded |
| `Type 'string' is not assignable to type 'number'` | Unparsed JSON / form values |
| `Excessive stack depth comparing types` | Recursive generic component; simplify or add intermediate type alias |

**Anti-pattern:** `as any` or `// @ts-ignore`. Prefer `unknown` + narrowing, or fix the source type.

---

## 00.7 Exercise

1. Create the Vite `react-ts` app and enable `noUncheckedIndexedAccess`.
2. Add a deliberate mistake: access `users[0].name` without checking `users[0]`; fix with optional chaining and an explicit guard.
3. Add ESLint type-aware config and fix one `no-floating-promises` violation in a fake `onClick` async handler (void the promise or use an inner async IIFE).

---

## 00.8 Checkpoint questions

1. What breaks if you disable `strictNullChecks` while using `useRef<HTMLInputElement>(null)`?
2. Why use `import type` for interfaces used only in annotations?
3. When is `skipLibCheck` safe to keep enabled?