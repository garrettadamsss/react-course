# Module 03: Components interacting

## Learning objectives

- Pass data down and events up with typed callbacks
- Lift shared state to the nearest common parent
- Use context sparingly to avoid prop drilling
- Build controlled inputs and coordinated sibling UI

---

## 3.1 Data down, events up

```tsx
type CounterProps = {
  value: number;
  onChange: (next: number) => void;
};

function Counter({ value, onChange }: CounterProps) {
  return (
    <button type="button" onClick={() => onChange(value + 1)}>
      {value}
    </button>
  );
}
```

Name callbacks `onX`; handlers in the parent `handleX`. Type the payload (`number`, `string`, a DTO)—not `any`.

---

## 3.2 Lifting state

When two siblings must stay in sync, move state to their parent:

```tsx
function FilteredList() {
  const [query, setQuery] = useState('');
  const visible = items.filter((i) => i.name.includes(query));

  return (
    <>
      <SearchField value={query} onChange={setQuery} />
      <ItemList items={visible} />
    </>
  );
}
```

The parent owns the truth; children stay presentational.

---

## 3.3 Controlled components

Input value comes from state; `onChange` updates state:

```tsx
type SearchFieldProps = {
  value: string;
  onChange: (value: string) => void;
};

function SearchField({ value, onChange }: SearchFieldProps) {
  return (
    <input
      value={value}
      onChange={(e) => onChange(e.currentTarget.value)}
      aria-label="Search"
    />
  );
}
```

---

## 3.4 Context for shared data

When many descendants need the same value, provide it once:

```tsx
type Theme = 'light' | 'dark';

const ThemeContext = createContext<Theme | null>(null);

export function ThemeProvider({
  theme,
  children,
}: {
  theme: Theme;
  children: React.ReactNode;
}) {
  return (
    <ThemeContext.Provider value={theme}>{children}</ThemeContext.Provider>
  );
}

export function useTheme(): Theme {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within ThemeProvider');
  return ctx;
}
```

Split contexts (theme vs dispatch) if only part of the tree needs updates—fewer rerenders.

---

## 3.5 Exercise

1. Build `FilteredList`: lifted `query` state, `SearchField` + list.
2. Add `ThemeProvider` and read theme in a nested component via `useTheme`.
3. Type an `onSelect: (id: string) => void` prop and call it from a list row.

---

## Checkpoint

1. When should state lift vs stay local?
2. Why throw if context is `null` instead of defaulting to `{}`?
3. What breaks if you use `value` without `onChange` on an input?