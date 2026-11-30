# Glossary

Short definitions for terms used in this course.

| Term | Meaning |
|------|---------|
| **Controlled component** | Input whose value is driven by React state and updated via `onChange`. |
| **Discriminated union** | Union type with a shared tag field (e.g. `status`) used to narrow branches. |
| **CSS module** | `.module.css` file where class names are locally scoped and imported as an object. |
| **`children`** | Props slot for nested JSX; usually typed as `React.ReactNode`. |
| **`ComponentProps<'button'>`** | All valid props for a native `<button>`, useful for wrappers. |
| **Context** | API to pass values through the tree without prop drilling at every level. |
| **Custom hook** | Function named `use*` that composes hooks and returns a stable contract. |
| **Exhaustive check** | `default: never` in `switch` so new union members cause compile errors. |
| **Fragment** | `<>...</>` — groups nodes without an extra DOM element. |
| **Lifted state** | State moved to a parent so siblings can share it. |
| **Narrowing** | TypeScript refinement after checks (`if (state.status === 'error')`). |
| **`ReactNode`** | Anything renderable in JSX (elements, strings, numbers, null, arrays). |
| **Reducer** | `(state, action) => state` function, often with `useReducer`. |
| **Search params** | Query string after `?` in the URL; good for filters and tabs. |
| **Synthetic event** | React’s wrapper around DOM events (`ChangeEvent`, `FormEvent`, etc.). |
| **`verbatimModuleSyntax`** | TS option requiring `import type` for type-only imports. |