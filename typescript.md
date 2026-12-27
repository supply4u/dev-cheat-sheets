# TypeScript cheat sheet

Practical utility types, narrowing patterns, and everyday strict-mode fixes.

## Built-in utility types

| Type | What it does | Example |
| --- | --- | --- |
| `Partial<T>` | Makes every property optional | `Partial<User>` |
| `Required<T>` | Makes every property required | `Required<Config>` |
| `Readonly<T>` | Prevents property reassignment | `Readonly<Settings>` |
| `Pick<T, K>` | Keeps only selected keys | `Pick<User, "id" \| "email">` |
| `Omit<T, K>` | Drops selected keys | `Omit<User, "password">` |
| `Record<K, V>` | Object map with typed keys and values | `Record<string, number>` |
| `ReturnType<F>` | Extracts a function's return type | `ReturnType<typeof load>` |
| `Awaited<T>` | Unwraps a `Promise` type | `Awaited<ReturnType<typeof fetchUser>>` |

## Narrowing `unknown` safely

```ts
function readErrorMessage(err: unknown): string {
  if (err instanceof Error) return err.message;
  if (typeof err === "string") return err;
  return "Unknown error";
}
```

## Discriminated unions

```ts
type ApiResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: string };

function handle(res: ApiResult<string>) {
  if (!res.ok) return res.error; // narrowed to { ok: false; error: string }
  return res.data;               // narrowed to { ok: true; data: string }
}
```

## `satisfies` vs `as`

Use `satisfies` to validate a literal's shape without widening its specific keys/values:

```ts
const routes = {
  home: "/",
  docs: "/docs",
} satisfies Record<string, string>;
// routes.home is still typed as "/" (not string)
```

## Generate interfaces from JSON

Try the browser converter at [devarmory.org/json-to-typescript/](https://devarmory.org/json-to-typescript/).
