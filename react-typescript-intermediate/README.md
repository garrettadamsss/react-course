# React + TypeScript: Intermediate Course

A **focused** module sequence for building typed React UIs: JSX through components, interaction, hooks, events, patterns, routing, and styles. Assumes you already know basic JavaScript and React; TypeScript tips appear where they matter for React code.

## Prerequisites

- JavaScript: functions, destructuring, modules, `async`/`await`
- React basics: function components, props, lists and keys, `useState` / `useEffect`
- TypeScript: interfaces, unions, optional properties (we go deeper as we go)

## Sandbox

The workspace root is already a Vite **react-ts** app with strict `tsconfig` and ESLint. Otherwise:

```bash
npm create vite@latest react-ts-course -- --template react-ts
cd react-ts-course
npm install
```

Keep `"strict": true` (and ideally `noUncheckedIndexedAccess`) in `tsconfig`.

## How to study

1. Work through modules **in order** (each builds on the last).
2. Type examples yourself in `src/`; reuse one growing app.
3. Finish the short exercise at the end of each module before moving on.

**Estimated time:** 20–35 hours.

---

## Curriculum

| # | Module | Focus |
|---|--------|--------|
| 00 | [Setup & strict TypeScript](./00-setup-and-tooling.md) | Vite, `tsconfig`, ESLint, project layout |
| 01 | [JSX](./01-jsx.md) | Expressions, fragments, TS in markup, narrowing for UI |
| 02 | [React components](./02-react-components.md) | Props, children, composition, extending elements |
| 03 | [Components interacting](./03-components-interacting.md) | Callbacks, lifted state, context, controlled UI |
| 04 | [Hooks](./04-hooks.md) | `useState`, `useRef`, `useEffect`, custom hooks |
| 05 | [Events, DOM, and refs](./05-events-dom-and-refs.md) | Events, forms, `forwardRef` |
| 06 | [React programming patterns](./06-react-programming-patterns.md) | Reducers, composition, feature structure |
| 07 | [Routing](./07-routing.md) | React Router, params, URL state |
| 08 | [React styles](./08-react-styles.md) | CSS modules, `className`, tokens, `CSSProperties` |
| — | [Glossary](./appendix-glossary.md) | Terms used in the modules |

---

## Suggested capstone (optional)

Extend `src/features/activity-feed/`: a small feed with filters in the URL, a typed reducer, and styled list rows. No separate capstone module—use patterns from 03, 06, 07, and 08.

---

## Further reading

- [React.dev — TypeScript](https://react.dev/learn/typescript)
- [React.dev — Learn React](https://react.dev/learn)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)