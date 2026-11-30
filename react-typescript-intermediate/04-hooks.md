# Module 04: Hooks

## Learning objectives

- Type `useState`, `useRef`, and `useEffect` correctly
- Build custom hooks with a clear return contract
- Handle cleanup and dependencies without stale closures

---

## 4.1 `useState`

```tsx
const [count, setCount] = useState(0);

const [user, setUser] = useState<User | null>(null);
```

Pass a generic when the initial value does not spell out the type (`null` → `User | null`):

```tsx
setCount((c) => c + 1);
setUser((u) => (u ? { ...u, name: 'Ada' } : null));
```

---

## 4.2 `useRef`

**DOM ref** — `.current` is `HTMLElement | null`:

```tsx
const inputRef = useRef<HTMLInputElement>(null);

useEffect(() => {
  inputRef.current?.focus();
}, []);
```

**Mutable instance** — hold latest callback without rerunning effects:

```tsx
const onSaveRef = useRef(onSave);
onSaveRef.current = onSave;
```

---

## 4.3 `useEffect`

Model async work with abort/cleanup:

```tsx
useEffect(() => {
  const ac = new AbortController();

  void (async () => {
    const res = await fetch('/api/items', { signal: ac.signal });
    // set state from res
  })();

  return () => ac.abort();
}, []);
```

List every value from the component body that the effect reads—stale bugs often mean a missing dependency (use `exhaustive-deps` as a hint, not a substitute for thinking).

---

## 4.4 Custom hooks

```tsx
type UseToggleResult = {
  on: boolean;
  toggle: () => void;
  setOn: (value: boolean) => void;
};

export function useToggle(initial = false): UseToggleResult {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((v) => !v), []);
  return { on, toggle, setOn };
}
```

Name hooks `use*`. Return an object or tuple and **document** the contract so callers stay typed.

---

## 4.5 Rules of hooks

- Call hooks only at the top level of function components or custom hooks
- Do not call hooks inside loops, conditions, or nested functions

---

## 4.6 Exercise

1. `useToggle` and wire it to a button.
2. `useRef` + `useEffect` to focus an input on mount.
3. `useFetchItems(signal)` custom hook returning `{ status, data, error }` as a union.

---

## Checkpoint

1. Why is `useRef<HTMLInputElement>(null)` typed with `| null` on `.current`?
2. When do you need an explicit generic on `useState`?
3. What should a `useEffect` cleanup return?