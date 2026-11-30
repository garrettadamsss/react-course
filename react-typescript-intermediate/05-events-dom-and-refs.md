# Module 05: Events, DOM, and refs

> Forms, DOM events, and refs—pair with [Module 04: Hooks](./04-hooks.md) and [Module 08: Styles](./08-react-styles.md) for inputs and layout.

## Learning objectives

- Use React’s event types for forms and keyboard interaction
- Type `forwardRef` and `useImperativeHandle` for reusable inputs
- Bridge DOM APIs (`FormData`, files) with TypeScript safely

---

## 5.1 Synthetic event types

```tsx
function SearchField({ onQuery }: { onQuery: (q: string) => void }) {
  const handleChange: React.ChangeEventHandler<HTMLInputElement> = (e) => {
    onQuery(e.currentTarget.value);
  };

  const handleKeyDown: React.KeyboardEventHandler<HTMLInputElement> = (e) => {
    if (e.key === 'Enter') {
      onQuery(e.currentTarget.value);
    }
  };

  return <input onChange={handleChange} onKeyDown={handleKeyDown} />;
}
```

Use `currentTarget` (element with handler) not `target` when you need the input’s value and the handler is on the input.

**Common elements:**

| Element | Change event |
|---------|----------------|
| `HTMLInputElement` | `ChangeEventHandler<HTMLInputElement>` |
| `HTMLTextAreaElement` | `ChangeEventHandler<HTMLTextAreaElement>` |
| `HTMLSelectElement` | `ChangeEventHandler<HTMLSelectElement>` |

---

## 5.2 Form submit

```tsx
const handleSubmit: React.FormEventHandler<HTMLFormElement> = (e) => {
  e.preventDefault();
  const data = new FormData(e.currentTarget);
  const email = data.get('email');
  if (typeof email !== 'string') return;
  // ...
};
```

`FormData.get` returns `FormDataEntryValue | null` — always narrow.

---

## 5.3 Checkbox and radio

```tsx
const onCheck: React.ChangeEventHandler<HTMLInputElement> = (e) => {
  setAccepted(e.currentTarget.checked); // boolean
};
```

Controlled checkbox: `checked={accepted}` not `value`.

---

## 5.4 `forwardRef` pattern

```tsx
type TextFieldProps = React.ComponentProps<'input'> & {
  label: string;
  error?: string;
};

export const TextField = React.forwardRef<HTMLInputElement, TextFieldProps>(
  function TextField({ label, error, id, ...inputProps }, ref) {
    const autoId = useId();
    const inputId = id ?? autoId;
    return (
      <div>
        <label htmlFor={inputId}>{label}</label>
        <input
          ref={ref}
          id={inputId}
          aria-invalid={error ? true : undefined}
          {...inputProps}
        />
        {error ? <p role="alert">{error}</p> : null}
      </div>
    );
  },
);
```

In React 19+, ref can be a prop on function components; until you standardize on 19, `forwardRef` remains the portable pattern.

---

## 5.5 `useImperativeHandle`

```tsx
export type DialogHandle = {
  focusCloseButton: () => void;
};

export const Dialog = React.forwardRef<DialogHandle, DialogProps>(
  function Dialog(props, ref) {
    const closeRef = useRef<HTMLButtonElement>(null);

    useImperativeHandle(ref, () => ({
      focusCloseButton() {
        closeRef.current?.focus();
      },
    }));

    return (
      <dialog open={props.open}>
        <button ref={closeRef} type="button" onClick={props.onClose}>
          Close
        </button>
      </dialog>
    );
  },
);
```

Expose **minimal** imperative API; prefer declarative props when possible.

---

## 5.6 Ref callback typing

```tsx
const [height, setHeight] = useState<number | null>(null);

const measureRef = useCallback((node: HTMLDivElement | null) => {
  if (node) setHeight(node.getBoundingClientRect().height);
}, []);
```

---

## 5.7 Drag, clipboard, and custom events

For non-standard events, extend carefully or use native `addEventListener` in effects with typed handlers:

```tsx
useEffect(() => {
  const handler = (e: ClipboardEvent) => {
    // ...
  };
  document.addEventListener('paste', handler);
  return () => document.removeEventListener('paste', handler);
}, []);
```

---

## 5.8 Exercise

1. Build `TextField` with `forwardRef` and error `aria-describedby` wiring.
2. Build a `useFocusTrap(containerRef)` hook typed for `HTMLElement | null`.
3. Submit handler that reads `FormData`, validates with manual type guards, and calls `onSubmit: (values: SignupValues) => void`.

---

## 5.9 Misused promises in handlers

ESLint `@typescript-eslint/no-misused-promises` flags:

```tsx
// Bad if rule enabled without async wrapper
<form onSubmit={async (e) => { e.preventDefault(); await save(); }} />

// OK pattern
const onSubmit: React.FormEventHandler<HTMLFormElement> = (e) => {
  e.preventDefault();
  void save();
};
```