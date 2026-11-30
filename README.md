# React + TypeScript course sandbox

Vite + React + strict TypeScript at the workspace root. Course modules live in [`react-typescript-intermediate/`](./react-typescript-intermediate/README.md).

## Scripts

- `npm run dev` — local dev server
- `npm run build` — typecheck + production build
- `npm run lint` — ESLint (type-aware)

## Project layout

```
src/
  app/                 # root shell (App)
  features/
    activity-feed/     # capstone grows here
  shared/
    ui/ api/ types/
```

Configured per [Module 00](./react-typescript-intermediate/00-setup-and-tooling.md): `strict`, `noUncheckedIndexedAccess`, and type-aware ESLint (`no-floating-promises`, `no-misused-promises`).