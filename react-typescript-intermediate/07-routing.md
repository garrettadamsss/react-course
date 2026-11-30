# Module 07: Routing

## Learning objectives

- Set up React Router with nested routes and an outlet shell
- Type route params and validate before using them
- Sync filters and tabs with URL search params

---

## 7.1 Install and shell

```bash
npm install react-router-dom
```

```tsx
import { createBrowserRouter, RouterProvider, Outlet } from 'react-router-dom';

function AppShell() {
  return (
    <div>
      <nav>{/* links */}</nav>
      <Outlet />
    </div>
  );
}

const router = createBrowserRouter([
  {
    path: '/',
    element: <AppShell />,
    children: [
      { index: true, element: <HomePage /> },
      { path: 'feed', element: <FeedPage /> },
      { path: 'feed/:activityId', element: <ActivityDetailPage /> },
      { path: '*', element: <NotFoundPage /> },
    ],
  },
]);

export function App() {
  return <RouterProvider router={router} />;
}
```

---

## 7.2 Params are strings—validate

Install a small parser (optional but recommended): `npm install zod`

```tsx
import { z } from 'zod';
import { Navigate, useParams } from 'react-router-dom';

const paramsSchema = z.object({
  activityId: z.string().uuid(),
});

export function ActivityDetailPage() {
  const parsed = paramsSchema.safeParse(useParams());
  if (!parsed.success) return <Navigate to="/feed" replace />;
  const { activityId } = parsed.data;
  return <ActivityDetail id={activityId} />;
}
```

Without validation, `activityId` is `string | undefined`—not a safe domain id.

---

## 7.3 Search params as UI state

Filters belong in the URL so links are shareable and refresh-safe:

```ts
const feedSearchSchema = z.object({
  types: z
    .string()
    .optional()
    .transform((s) => (s ? s.split(',') : [])),
});

export type FeedSearch = z.infer<typeof feedSearchSchema>;
```

```tsx
import { useSearchParams } from 'react-router-dom';

export function useFeedSearch() {
  const [searchParams, setSearchParams] = useSearchParams();
  const parsed = feedSearchSchema.safeParse(Object.fromEntries(searchParams));
  const filter = parsed.success ? parsed.data : { types: [] as string[] };

  const setTypes = (types: string[]) => {
    const next = new URLSearchParams(searchParams);
    if (types.length) next.set('types', types.join(','));
    else next.delete('types');
    setSearchParams(next, { replace: true });
  };

  return { filter, setTypes };
}
```

---

## 7.4 Typed links

```tsx
import { Link } from 'react-router-dom';

<Link to={`/feed/${activity.id}`}>Open</Link>
```

Keep path builders in one module (`routes.ts`) so renames stay centralized.

---

## 7.5 Exercise

1. Add `/feed` and `/feed/:activityId` routes under `AppShell`.
2. Parse `types` from search params; drive list filtering from URL.
3. Redirect invalid `activityId` to `/feed`.

---

## Checkpoint

1. Why is the URL “application state”?
2. What is `useParams()` missing without runtime validation?
3. When should you use `replace: true` on `setSearchParams`?