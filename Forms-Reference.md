Helpers that make form-validation errors translatable and live: the schema reports a code and params, and the message is looked up in the active locale when it is displayed, so switching languages updates visible errors without re-validating. Works with Standard Schema validators (Zod, Valibot, ArkType), React Hook Form, TanStack Form and Conform. The Zod, Valibot and form-library types are structural, so none of them is a dependency of `@typedintl/core`. Guide: [Forms](Integrating-with-Forms).

```ts
import {
  createZodV4ErrorMap,
  formatError,
  formatFieldError,
  typedResolver,
  applyRHFApiErrors,
  applyTanStackApiErrors,
  tiError,
} from "@typedintl/core/forms";
```

## Core concepts

- A **`TypedIntlError`** is `{ code, params?, message? }`: a catalog key (for example `validation.too_small`) plus interpolation params, with the library's own message as a fallback.
- Without a translator `t`, mappers and resolvers **encode** an error as a string that starts with the control character U+001E (`encodeError`), so it can travel through string-only channels (a schema's `message`, a form library's error state). Display it with `formatError` or `formatFieldError`, which decode it and translate with the current locale.
- With a translator `t`, the message is translated immediately (a snapshot for the locale at validation time).

## Formatting and the codec

| Function                                | Signature                                                                  | Description                                                                                                                                                                                                |
| --------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `formatError(error, t, options?)`       | `(error: unknown, t: FormTranslator, options?: IssueMapOptions) => string` | Format a raw Standard Schema issue, `TypedIntlError`, encoded string, translated server error or plain string. Never throws; unusable input yields `""`. `t` may be an array of translators, tried in order. A code is looked up as `<namespace>.<code>`, then `<code>`, then `<namespace>.<code>.message`. With no translation it returns what `onUntranslated` gives, else (with `untranslated: "show"`) the library message, then the code; an encoded key with no translation always yields `""`. |
| `createFormErrorFormatter(t, options?)` | `(t, options?) => (error: unknown) => string`                              | A bound `formatError`.                                                                                                                                                                                     |
| `encodeError(error)`                    | `(error: TypedIntlError) => string`                                        | Encode into a `\u001Eti:` string (params are JSON-normalized).                                                                                                                                             |
| `decodeError(raw)`                      | `(raw: unknown) => TypedIntlError \| undefined`                            | Decode an encoded string; `undefined` for anything else.                                                                                                                                                   |
| `tiError(code, params?)`                | `(code, params?) => TypedIntlError`                                        | Build an error against the registered catalog (the code is type-checked when a [`Register`](Core-Reference#types)ed instance exists) or a custom code.                              |

`FormTranslator` is a typedintl `t` function or any `(key, params?) => string`.

**`formErrors<Catalog>()`** returns an encoder typed by a catalog or one namespace of it: `error(code, params?)` encodes a code with its message's params, `error.rendered(code, shape)` declares a code the display renders from typed values (spread `.render(fn)` into the formatter's `render` option), and `error.raw(code, values)` encodes untyped values. The result is a string a schema takes as its message:

```ts nocheck
const error = formErrors<LookupPath<CatalogContract, "error.form">>();
const schema = z.object({ phone: z.string().min(1, error("required")) });
const format = createFormErrorFormatter(t, { namespace: "error.form" });
```

[`typedintl check`](CLI-Reference#rules) counts every code passed to an encoder as a use of its full key (`error.form.required` above), so form codes need no `ignoreUnused` entry. It reads the prefix from the type argument: `LookupPath<Catalog, "error.form">`, `Catalog["error"]["form"]`, `typeof en.signup`, or a type alias of one of them in the same file. It also follows a code kept in a `const` string another file exports (`error(REASON)`), and an encoder passed to a named function (`photoErrors(createError, "photo")`): the codes the function passes to that parameter count as used in the namespace of every encoder its callers pass. See [CLI reference](CLI-Reference#rules) for the limits.

**`IssueMapOptions`** (also the base of the other option types):

| Option      | Type                       | Default        | Description                                                                                                                                                      |
| ----------- | -------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prefix`    | `string`                   | `"validation"` | Catalog prefix for library issue codes: a `too_small` issue maps to `validation.too_small`.                                                                      |
| `namespace` | `string`                   | `"errors"`     | Catalog namespace tried first for a code: `auth.taken` looks up `errors.auth.taken`, then `auth.taken`. Codes under `prefix` are looked up as-is. `""` for none. |
| `has`       | `(key: string) => boolean` | none           | Key probe (typically `intl.has`) so a missing namespaced key is skipped without firing `onMissing`.                                                              |
| `untranslated` | `"show" \| "hide"` | by build | For an error with no translation (a plain string, a library issue whose code has none, or an encoded key with no message): `"show"` returns its library message or key, `"hide"` returns `""`. Without the option, errors show in development and tests; a production build (the rule of the default `missing` of `createIntl`) renders the translated `<prefix>.invalid` message, or `""` when the catalog has none. |
| `onUntranslated` | `(untranslated: UntranslatedFormError) => string \| undefined` | none | Called for each error that cannot be translated. A string it returns is shown instead; `undefined` leaves the error to `untranslated`. |
| `render` | `Record<string, FormErrorRenderer>` | none | Renderers by code, tried before the translator (spread `error.rendered(...).render(fn)` here). `undefined` from a renderer counts as untranslated. |

## Schema mappers and error maps

| Function                            | Description                                                                                                                                                             |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mapStandardIssue(issue, options?)` | Map any Standard Schema v1, Zod v4, Zod Mini, Valibot v1 or `TypedIntlError` issue to a `TypedIntlError`. Unrecognized input maps to `<prefix>.invalid`.                |
| `mapZodV4Issue(issue, options?)`    | Map a Zod v4 or Zod Mini issue: `{ code: "validation.too_small", params: { minimum: 3, ... } }`.                                                                        |
| `mapValibotIssue(issue, options?)`  | Map a Valibot v1 issue: `{ code: "validation.min_length", params: { requirement: 3 } }`.                                                                                |
| `createZodV4ErrorMap(options?)`     | A Zod v4 `$ZodErrorMap` for `z.config({ customError })` or per-schema `error`. With `options.t` it translates immediately; otherwise it encodes for live retranslation. |
| `createZodMiniErrorMap(options?)`   | The same for `zod/mini`.                                                                                                                                                |

`ErrorMapOptions` is `IssueMapOptions` plus `t?: FormTranslator` and `registry?`. With an [error contract](Error-Contract) `registry`, issues map onto its codes through the table `problems.validation()` uses on the server (`validation.min_length`, `validation.greater_than`, `validation.min_date`, ...; see [`mapIssueToCode`](Errors-Reference#mapissuetocodeissue-iscode)), and a custom issue may carry a registry code through `tiError(registry, code, params)`.

```ts
import { createZodV4ErrorMap, formatError } from "@typedintl/core/forms";
import * as z from "zod/v4";

// encode issues; translate when displayed
z.config({ customError: createZodV4ErrorMap() });

const result = z.string().min(3).safeParse("ab");
const message = result.error?.issues[0]?.message ?? "";
formatError(message, (key, params) => `${key} ${JSON.stringify(params)}`);
// 'validation.too_small {"origin":"string","minimum":3,"inclusive":true}' (a real `t` returns the catalog text)
```

## React Hook Form

| Function                                         | Description                                                                                                                                                                                                                                           |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `typedResolver(schema, options?)`                | A resolver for `useForm({ resolver })` with no `@hookform/resolvers` dependency. Takes any Standard Schema v1 schema; `useForm` infers values from the schema input and `handleSubmit` values from its output. `options`: `IssueMapOptions` plus `t`. |
| `formatFieldError(fieldError, t, options?)`      | Display message for an RHF `FieldError`, an encoded string or nothing (`""`).                                                                                                                                                                         |
| `applyRHFError(setError, path, error, options?)` | Apply one typed or encoded error to RHF's `setError`. An empty `path` targets the root error.                                                                                                                                                         |
| `applyRHFApiErrors(setError, payload, options?)` | Apply an [API error payload](#api-error-payloads) to RHF through `setError`.                                                                                                                                              |

`ApplyRHFErrorsOptions` extends `TypedResolverOptions` (`IssueMapOptions` plus `t`) with:

| Option     | Type       | Default              | Description                                                                                                                                                |
| ---------- | ---------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fieldMap` | `FieldMap` | none                 | Renames server field paths to form field names: a table keyed by bracket or dot path, or a function returning the target path (or `undefined` to keep it). |
| `rootName` | `string`   | `"root.serverError"` | Field name used for form-level errors.                                                                                                                     |

```tsx
import { useForm } from "react-hook-form";
import { createIntl } from "@typedintl/core";
import {
  applyRHFApiErrors,
  formatFieldError,
  typedResolver,
} from "@typedintl/core/forms";
import * as z from "zod/v4";

const en = {
  validation: { too_small: "Too short" },
  errors: { taken: "Already taken" },
} as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });
const schema = z.object({ email: z.string().min(3) });

export function SignUp() {
  const form = useForm({ resolver: typedResolver(schema) });
  return (
    <form
      onSubmit={form.handleSubmit(() =>
        applyRHFApiErrors(
          form.setError,
          { fields: [{ path: "email", code: "taken" }] },
          { t: intl.t },
        ),
      )}
    >
      <input {...form.register("email")} />
      <p>{formatFieldError(form.formState.errors.email, intl.t)}</p>
    </form>
  );
}
```

## TanStack Form

| Function                                    | Description                                                                                                                                                         |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `applyTanStackApiErrors(form, payload, options?)`   | Apply an API error payload to a TanStack Form through `setErrorMap`; returns the map applied. `options`: `fieldMap` and `channel`. |
| `toServerValidateResult(payload, options?)` | Convert a payload to the `{ form?, fields }` map TanStack Start's `createServerValidate` expects (bracket-notation field names).                                    |

| Option     | Type                       | Default      | Description                                     |
| ---------- | -------------------------- | ------------ | ----------------------------------------------- |
| `fieldMap` | `FieldMap`                 | none         | Renames server field paths to form fields.      |
| `channel`  | `"onServer" \| "onSubmit"` | `"onServer"` | TanStack validation channel to write errors to. |

## Conform

`formatConformErrors(errors, t, options?)` formats a Conform `field.errors` array to `string[]` (empty messages removed), or a `submission.error` map (`{ field: errors[] }`) to the same keys with formatted arrays.

## API error payloads

`ApiErrorPayload` is the shape the `apply*` helpers read; build it from your backend's response.

| Field                                            | Type                                              | Description                                                                                                                            |
| ------------------------------------------------ | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `code`, `key`, `params`, `message`, `translated` | `string`, `string`, `Record`, `string`, `boolean` | Form-level error: a code or catalog key, params, a message that is final when `translated` is true.                                    |
| `form`                                           | `unknown`                                         | Explicit form-level error; takes precedence over `code` and `message`.                                                                 |
| `fields`                                         | `ApiFieldErrorInput[] \| Record<string, unknown>` | Field errors as an array `{ path \| bracketPath \| dotPath, code \| key, params, message, translated }` or a `{ path: error }` record. |
| `issues`                                         | `StandardSchemaIssue[]`                           | Schema issues, used when `fields` is absent.                                                                                           |

## Path helpers

`parseFieldPath`, `formatPath`, `toBracketPath` and `toDotPath` (re-exported from the shared package) convert between `items.0.name`, `items[0].name` and segment arrays; `parseFieldPath` rejects unsafe segments such as `__proto__`.

## Types

`TypedIntlError`, `TranslatedError`, `StandardSchemaV1`, `StandardSchemaIssue`, `ZodV4IssueLike`, `ValibotIssueLike`, `ZodV4ErrorMap`, `ErrorMapOptions`, `IssueMapOptions`, `TypedResolverOptions`, `TypedResolverResult`, `ApplyRHFErrorsOptions`, `ApplyApiErrorsOptions`, `ServerValidateOptions`, `ApiErrorPayload`, `ApiFieldErrorInput`, `FieldMap`, `FieldPath`, `PathStyle`, `RHFFieldError`, `RHFSetErrorFn`, `TanStackErrorMap`, `TanStackFormLike`, `CatalogCode`, `FormTranslator`.

## Related

- [`@typedintl/core/errors`](Errors-Reference): the same idea for whole-request API errors
- [Type safety](Type-Safety): registering the catalog so `tiError` checks codes
