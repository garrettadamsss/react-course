# Module 06: React programming patterns

## Learning objectives

- Centralize complex UI state with reducers and discriminated actions
- Compose UI with compound components and custom hooks
- Organize features so types and dependencies stay clear

---

## 6.1 Reducers for multi-step UI state

When updates branch and intertwine, use `useReducer`:

```ts
type CounterAction =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset'; payload: number };

function counterReducer(state: number, action: CounterAction): number {
  switch (action.type) {
    case 'increment':
      return state + 1;
    case 'decrement':
      return state - 1;
    case 'reset':
      return action.payload;
    default: {
      const _exhaustive: never = action;
      return _exhaustive;
    }
  }
}
```

Each `action.type` narrows `payload`—no optional fields that only apply sometimes.

---

## 6.2 Reducer + context (small “stores”)

```tsx
const FeedDispatchContext = createContext<React.Dispatch<FeedAction> | null>(
  null,
);
const FeedStateContext = createContext<FeedState | null>(null);

export function FeedProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(feedReducer, initialFeedState);
  return (
    <FeedStateContext.Provider value={state}>
      <FeedDispatchContext.Provider value={dispatch}>
        {children}
      </FeedDispatchContext.Provider>
    </FeedStateContext.Provider>
  );
}
```

Keep dispatch separate from state so components that only call `dispatch` do not rerender on every state change.

---

## 6.3 Extract logic into custom hooks

Pattern: component renders; hook owns state, effects, and handlers.

```tsx
function useActivityFeed() {
  const [state, dispatch] = useReducer(feedReducer, initialFeedState);
  // fetch, subscriptions, derived selectors
  return { state, dispatch, visibleItems };
}

function FeedPage() {
  const { visibleItems, dispatch } = useActivityFeed();
  // markup only
}
```

---

## 6.4 Compound components (light)

Share implicit layout via context inside one feature:

```tsx
function Tabs({ children }: { children: React.ReactNode }) {
  const [active, setActive] = useState(0);
  return (
    <TabsContext.Provider value={{ active, setActive }}>
      {children}
    </TabsContext.Provider>
  );
}

Tabs.List = TabList;
Tabs.Panel = TabPanel;
```

Callers get a readable tree: `<Tabs><Tabs.List />…</Tabs>`.

---

## 6.5 Feature folders

```
src/features/activity-feed/
  types.ts
  reducer.ts
  components/
  hooks/
```

**Rule:** `reducer.ts` and `types.ts` must not import React components. Components import hooks and dispatch.

---

## 6.6 Exercise

1. Add `FeedAction` union + `feedReducer` with `EVENTS_LOADED` and `FILTER_SET`.
2. Split `FeedStateContext` / `FeedDispatchContext`.
3. Refactor one “fat” component into `useActivityFeed` + thin JSX.

---

## Checkpoint

1. Why use `never` in the reducer `default` arm?
2. When is context + reducer better than many `useState` calls?
3. Why should `reducer.ts` avoid importing `.tsx` files?