# Zod cheat sheet

Quick patterns for validating JSON, API payloads, and environment variables with Zod.

## Object schema + inferred type

```ts
import { z } from "zod";

export const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  age: z.number().int().nonnegative().optional(),
  bio: z.string().nullable(),
});

export type User = z.infer<typeof UserSchema>;
```

## `optional()` vs `nullable()` vs `nullish()`

| Method | Accepts `undefined` | Accepts `null` |
| --- | --- | --- |
| `.optional()` | Yes | No |
| `.nullable()` | No | Yes |
| `.nullish()` | Yes | Yes |

## `safeParse` for API / form input

```ts
const parsed = UserSchema.safeParse(input);
if (!parsed.success) {
  console.error(parsed.error.flatten());
} else {
  const user: User = parsed.data;
}
```

## Coercing strings from query params or env

```ts
const EnvSchema = z.object({
  PORT: z.coerce.number().int().default(3000),
  DEBUG: z.enum(["true", "false"]).transform((v) => v === "true"),
});
```

## Generate Zod schemas from JSON

Try the browser generator at [devarmory.org/json-to-zod/](https://devarmory.org/json-to-zod/).
