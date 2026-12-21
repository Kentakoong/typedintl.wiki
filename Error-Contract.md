An error contract is one registry of every error code an API can return: its HTTP status, where the UI shows it, and typed params. The server throws problems from it, the client decodes and renders them from it, and the catalog is checked against it once. There is nothing to generate for TypeScript: the registry object is the type.

This guide covers authoring the registry, using it on the server and in the browser, forms, sharing it with other repos and languages, and the versioning rules. The API reference is in [Errors](Errors-Reference#error-contract). For APIs you do not control, keep using [`createErrorResolver`](Integrating-with-API-Errors).

## Authoring the registry

```ts group="guide"
// contract/errors.ts
import { defineErrors, p, validationCodes } from "@typedintl/core/errors/registry";

export const apiErrors = defineErrors({
  name: "example-api",
  version: "1.0.0",
  typeBase: "https://errors.example.com/",
  extends: [validationCodes],
  domains: ["auth", "credits"],
  enums: { plan: ["free", "pro"] },
  codes: {
    "auth.email_taken": {
      status: 409,
      surface: "field",
      params: { email: p.string() },
      title: "Email already registered",
    },
    "credits.insufficient": {
      status: 402,
      params: {
        required: p.integer(),
        balance: p.integer(),
        resetsAt: p.datetime().optional(),
      },
    },
    "credits.plan_required": {
      status: 403,
      surface: "screen",
      params: { plan: p.enum("plan") },
    },
  },
});

export type ApiErrors = typeof apiErrors;
```

A registry module imports from `@typedintl/core/errors/registry`, the light entry: it holds `defineErrors`, `p`, `validationCodes`, `errorFacts`, `isKnownCode`, `codeFromLegacyNumber`, `codeListField` and the registry types, but not the error client, problem factory, resolver or validator. `@typedintl/core/errors` re-exports the same names, so importing `defineErrors` from there works too, and costs the client wherever the bundler cannot drop it. `defineErrors` does no work when the module loads: it builds the code table, enums and domains the first time each is read. The development-time validation (naming, domains, the no-prefix rule, retired reuse, param types, parents that define a code differently) runs when an error client or problem factory is first made from the registry, and `typedintl check`, `typedintl gen errors` and `assertValidRegistry(registry)` report the same issues on demand. A registry may be frozen or sealed (`Object.freeze`, an immutable-state library's deep freeze) before or after it is first read.

Each code has a `status` (an HTTP error status from 400 to 599, required unless `origin` is `"client"`), a `surface` (`toast`, `field`, `form` or `screen` by default; `toast` when omitted), an `origin` (`server`, `client` or `both`; `server` by default), `retryable`, `safeDetails` and `params`. Params are required unless you call `.optional()`.

`extends: [validationCodes]` adds the validation preset: `validation.{failed, required, min, max, greater_than, less_than, min_date, max_date, min_length, max_length, length, one_of, format, type}` and `request.{malformed, not_found, body_too_large}`. The transport codes `network.offline`, `network.timeout`, `network.aborted`, `response.invalid` and `internal.unexpected` are always merged in. Own codes win over `extends`; when two parents define a code or enum differently, the first parent wins and the development-time validation reports the collision.

### Naming rules

- Codes have 2 to 4 lowercase segments: `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*){1,3}$`.
- The first segment is a declared domain.
- No code is a prefix of another (`auth.email` and `auth.email.taken` cannot both exist), because messages nest by segment.
- `enums`, `generic`, `support` and `fields` are reserved first segments (they are catalog sections).
- A code listed in `retired` can never be defined again. Codes are never renamed: retire the old one and add a new one.

At the offending code, these are type errors: uppercase letters, a missing or undeclared domain, reserved segments, a segment that does not start with a letter, more than 4 segments, retired reuse, a missing `status`, a `surface` outside the registry's `surfaces`, and a `p.object()` param outside a list. Two rules are runtime only: the no-prefix rule, and characters outside `[a-z0-9_]` other than common punctuation. `defineErrors` validates the whole registry in development (`process.env.NODE_ENV` is not `"production"`) and throws a `TypeError` listing every issue. Production builds drop the validator, and so does a browser without a bundler (there is no `process`). Pass `defineErrors(registry, { validate: false })` to skip it. To validate anywhere else, in a test or at server start-up, call `assertValidRegistry(registry)`. `validateRegistry(json)` runs the same checks on a JSON registry, and rejects unknown fields at every level, as the JSON Schema does.

The registry `name` is sent in the `Typedintl-Contract` header and written into generated code, so it must match `^[A-Za-z0-9@][A-Za-z0-9@._/-]*$` (for example `example-api` or `@acme/api`). `typeBase` must be an absolute URI, such as `https://errors.example.com/` or `urn:acme:errors:`.

### Param types

Every param type has exactly one JSON encoding. Decoded params stay JSON-native (no `Date` objects), so problems survive SSR, query caches and `postMessage`. Formatting happens only when a message renders.

| Builder               | Wire JSON                                     | Decoded TS                        | What the message sees                              |
| --------------------- | --------------------------------------------- | --------------------------------- | -------------------------------------------------- |
| `p.integer()`         | safe integer                                  | `number`                          | `number`: `{n}`, `{n, number}`, `plural`           |
| `p.number()`          | finite number                                 | `number`                          | `number`                                           |
| `p.string()`          | string                                        | `string`                          | `string`: `{s}`, `select`                          |
| `p.boolean()`         | `true` / `false`                              | `boolean`                         | `"true" \| "false"`: `select`                      |
| `p.enum("name")`      | one of the enum values                        | the values (plus unknown strings) | `{x}`: label from `errors.enums.<name>.<value>`; `select`: the wire value |
| `p.list(of)`          | array                                         | `readonly T[]`                    | `Intl.ListFormat` string, plus its length as `{xCount}` |
| `p.object(fields)`    | object (only as a list item)                  | object                            | rendered through its first field inside a list     |
| `p.datetime()`        | RFC 3339 UTC, `"2026-09-30T16:59:59Z"`        | `DateTimeString`                  | date and time in the viewer's (or `timeZone`) zone |
| `p.date()`            | `"YYYY-MM-DD"`                                | `PlainDateString`                 | calendar date                                      |
| `p.durationSeconds()` | non-negative integer                          | `number`                          | localized duration                                 |
| `p.money()`           | `{ "amountMinor": 12345, "currency": "THB" }` | `Money`                           | localized amount                                   |
| `p.bytes()`           | non-negative integer                          | `number`                          | localized size (`1.5 kB`)                          |
| `p.currency()`        | ISO 4217 code                                 | `CurrencyCode`                    | localized currency name                            |

Formatted types (enum, list, datetime, date, duration, money, bytes, currency) reach ICU as finished strings, so write them as plain `{x}`, never `{x, number}` or `{x, date}`. Dates use the locale's own calendar and digits, as `{d, date}` does in a message: a Thai date shows the Buddhist year.

Two exceptions read the raw value:

- **Enum select.** A `select` on an enum param gets the wire value, so `{reason, select, expired {…} used {…} other {…}}` works. A value the client's registry does not know yet (a newer server) reaches `other` instead of dropping the message. A message prints an enum param (its label) or selects on it (its wire value), never both. Every case must be a value of the enum or `other`; on a boolean param, `true`, `false` or `other`.
- **List count.** Each list param `x` also gives `{xCount}`, its length, for a plural: `{courses} {coursesCount, plural, one {uses} other {use}} this.` It is an integer, optional when the list is, and a declared param of that name wins. `MessageArgsOf` includes it; `MessageParamDefsOf<R, C>` gives a code's params with the counts.

### Context params

Some values only the client knows: a product name, a seat limit, whether the screen holds unsaved work. Declare them as `context`, and the client fills them in for every message:

```ts nocheck
const apiErrors = defineErrors({
  name: "example-api",
  version: "1.0.0",
  domains: ["billing"],
  context: { productName: p.string(), unsavedWork: p.boolean() },
  codes: { "billing.seat_limit": { status: 409, params: { limit: p.integer() } } },
});

createErrorClient(apiErrors, {
  intl,
  context: () => ({ productName: org.productName, unsavedWork: form.dirty }),
});
```

Context params work like this:

- Every message, title, action, generic message and support text may use them, typed by their declared types.
- A server never sends them and cannot override them.
- `context` is an object, or a function read on every message. It is required when the registry declares context params.
- A param the option does not give (missing, of the wrong type, or the function throws) is reported as `invalid-context`. A message that uses it falls back instead of showing a raw `{placeholder}`.
- They are not part of the contract hash. `contract diff` lists their changes as `client` changes, outside the version bump check.

A registry pulled from a server has no context params. Wrap it in a client registry:

```ts nocheck
export const clientErrors = defineErrors({
  name: apiErrors.name,
  version: apiErrors.version,
  domains: [],
  extends: [apiErrors],
  codes: {},
  context: { productName: p.string(), unsavedWork: p.boolean() },
});
```

The wrapper keeps the server's name, version, hash and `extensions`: a registry that extends exactly one other, with no `extensions` of its own, keeps that one's. Its type keeps them too, so `codeFromLegacyNumber` and `codeListField` work on the wrapper. So `contract check`, `contract diff` and the `Typedintl-Contract` skew check still match. Point the config's `errors.registry` at the wrapper, so `typedintl check` and the client read the same params.

On the server, `datetime` takes a `Date` or a `DateTimeString`, `date` takes a `PlainDateString` and `currency` takes an uppercase `CurrencyCode`. Some values pass the types but break the contract: a negative `bytes` or `durationSeconds`, a fractional `amountMinor`, `NaN`, a `bigint`, an impossible date. `toBody` rejects those and sends `internal.unexpected`.

## Messages

`errorMessages(registry, syntax)` checks one locale's errors catalog where it is written. Use it for every locale, not only the default one:

```ts group="guide"
// locales/en/errors.ts
import { errorMessages } from "@typedintl/core/errors";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { apiErrors } from "../../contract/errors";

export const errors = errorMessages(
  apiErrors,
  icuSyntax,
)({
  auth: {
    email_taken: {
      message: "{email} is already registered.",
      title: "Email taken",
      action: "Sign in instead",
    },
  },
  credits: {
    insufficient: {
      message:
        "You need {required, plural, one {# credit} other {# credits}}; you have {balance}.",
    },
    plan_required: { message: "This needs the {plan} plan." },
  },
  validation: {
    failed: { message: "Some fields need attention." },
    required: { message: "Required." },
    min: { message: "Must be at least {min, number}." },
    max: { message: "Must be at most {max, number}." },
    greater_than: { message: "Must be greater than {min, number}." },
    less_than: { message: "Must be less than {max, number}." },
    min_date: { message: "Must be {min} or later." },
    max_date: { message: "Must be {max} or earlier." },
    min_length: {
      message:
        "Must be at least {min, plural, one {# character} other {# characters}}.",
    },
    max_length: {
      message:
        "Must be at most {max, plural, one {# character} other {# characters}}.",
    },
    length: { message: "Must be exactly {length} long." },
    one_of: { message: "Choose one of {values}." },
    format: { message: "Invalid {format}." },
    type: { message: "Expected {expected}." },
  },
  request: {
    malformed: { message: "The request was malformed." },
    not_found: { message: "Not found." },
    body_too_large: { message: "The request is too large." },
  },
  enums: {
    plan: { free: "Free", pro: "Pro", _other: "another" },
    length_unit: { characters: "characters", items: "items" },
  },
  generic: {
    client: { message: "That didn't work. Check and try again." },
    server: {
      title: "Something went wrong",
      message: "Something went wrong on our side.",
    },
    network: { title: "You're offline", message: "Check your connection." },
    404: { title: "Not found", message: "This doesn't exist or was deleted." },
  },
  support: "Error ID: {id}",
});
```

The checker:

- requires a `message` for every code (transport codes are optional and fall back to the generic copy)
- allows only declared, required params (and context params) in messages
- checks how each placeholder is used against its param type, and every `select` case of an enum or boolean param
- keeps `title` and `action` free of code params, because they render degraded problems; they may use context params
- requires the label of every enum value that a message prints (an enum that messages only select on, or never use, needs none)
- requires `generic.{client,server,network}.message` and `support`
- lets generic copy (`generic.<class or status>.{message,title}`) use context params only, since it stands in for any problem
- rejects keys the registry does not know: a stale code that was removed, a misspelled code or part (`messge`), an enum value that does not exist, a generic key that is no class or 4xx/5xx status (`generic.600`), quoted or not. `fields.*` is free for field labels.

Mistakes are type errors that name the key:

```txt
Property '"[typedintl] errors.credits.insufficient.message uses {resetsAt}: optional params cannot appear in messages"' is missing …
Property '"[typedintl] errors.checkout.price_changed.message uses {total} as a number or date but money params are pre-formatted strings: write {total}"' is missing …
Property '"[typedintl] errors.request.not_found.message is missing (code request.not_found)"' is missing …
Property '"[typedintl] errors.credits.gone.message is not in the contract (a stale or misspelled code, part or enum value)"' is missing …
```

Pass the syntax adapter (`icuSyntax`), or a syntax id whose module the program imports (`"icu"` after `import "@typedintl/core/syntax/icu"`). The id of a syntax that is not loaded is a type error, because its placeholders could not be checked.

Write every locale's errors catalog with `errorMessages`, not as `LocaleShape<typeof en>`. `LocaleShape` only checks that the keys match. It accepts `{emial}` and keeps stale codes. `createErrorClient` and `defineI18n({ errors })` check the default catalog again. `typedintl check` checks every locale, JSON catalogs included.

### Generic copy

Generic copy stands in when a code's own message cannot be shown: an unknown code, a degraded problem, a transport code without a message, or a message whose params cannot be shown. Each entry is `{ message, title? }`:

- under a status class: `generic.client` (4xx), `generic.server` (5xx, and any other status: none, 0, 1xx to 3xx, 600 and up), `generic.network` (`network.*` codes). Every catalog needs the three messages.
- under a 4xx or 5xx status, such as `generic.404` or `generic.409`, tried before its class.

A problem is matched by its own status, else its code's registry status. `network.*` codes use `generic.network` only.

### Spreading messages over namespaces

A page can load only the error messages it needs. Pass a list of namespaces to read each key from the first that has it, for example the generic copy in a small shared namespace and every code's message in a larger one:

```ts nocheck
bindErrors(apiErrors, { namespace: [errors, sharedErrors] });
```

`defineI18n({ errors })` checks that the namespaces together hold every code. Check each part where it is written with `errorMessages(registry, syntax, { part: true })`: what a part holds must fit the registry, but it need not hold everything. `useErrorClient` loads every namespace in the list.

### Checking a catalog without importing the registry

`errorMessages(apiErrors, syntax)` imports the registry's value. An app that [loads its registry on first use](#loading-the-registry-on-first-use) would get it back in the first load that way. Check the catalog from the registry's type instead; `import type` is erased from the build:

```ts nocheck
// locales/en/errors.ts
import { errorMessages } from "@typedintl/core/errors";
import type { apiErrors } from "../../contract/errors";

export const errors = errorMessages<typeof apiErrors, "icu">()({
  auth: { email_taken: { message: "{email} is already registered." } },
  // …every code, and the generic copy, as above
});
```

The check is the same. The syntax and `part` are type arguments: `errorMessages<typeof apiErrors, "icu", true>({ part: true })({ … })`. `errorMessages({ part: true })({ … })` without the registry type argument is a type error, since it would check nothing.

## Backend

```ts group="guide"
// server/problems.ts
import { createProblems } from "@typedintl/core/errors";
import { z } from "zod";
import { apiErrors } from "../contract/errors";

export const problems = createProblems(apiErrors, {
  requestId: () => crypto.randomUUID(),
  onInternal: (error, requestId) => {
    console.error(requestId, error);
  },
});

const signup = z.object({ email: z.email(), password: z.string().min(8) });

export async function handleSignup(request: Request): Promise<Response> {
  try {
    const result = signup.safeParse(await request.json());
    if (!result.success) throw problems.validation(result.error.issues);
    if (result.data.email === "taken@example.com") {
      // A conflict on one input is a field error: 422 with errors[], see below.
      throw problems.validation([
        problems.field("email", "auth.email_taken", {
          email: result.data.email,
        }),
      ]);
    }
    return Response.json({ ok: true });
  } catch (error) {
    return problems.toResponse(error);
  }
}
```

- `problem(code, params, options?)` returns a throwable `ProblemError`. The params argument is required exactly when the code has required params, and each param is typed. A code without params takes none (`{}` or `undefined`). `options` takes `detail`, `retryAfter`, `cause` and `fields`, typed as the registry's field problems.
- Only declared params are sent. `problem("auth.email_taken", user)` sends `email`, never `user.passwordHash`, and list items keep only their declared fields. In development, `onInternal` gets a `TypeError` naming the params that were dropped.
- `field(path, code, params)` builds an `errors[]` entry for a code whose surface is `field`. `validation(input)` wraps Standard Schema issues (mapped through the same Zod table the client uses) or field problems in `validation.failed`. It needs the `validationCodes` preset: without `validation.failed` in the registry, `problems.validation` is typed `never`.
- `toBody(error)` / `toResponse(error)` never throw. Unknown errors, problems from other registries, client-origin codes (a server never sends `network.*` or other `origin: "client"` codes; `problem()` and `field()` reject them at the type level), codes with `visibility: "internal"` (on the problem or one of its fields, so neither the code nor its developer title reaches the wire) and problems that cannot be encoded become `internal.unexpected` (500) without leaking their message. A problem cannot be encoded when its params do not match their declared types (this catches `as any` and JavaScript callers), when its body is not serializable, or when a callback throws. `onInternal` receives the cause with the request id. It is called once for every 5xx response: `internal.unexpected` and any registered 5xx code you throw (it then receives the `ProblemError`, whose `cause` is the underlying error). The generated Go (`OnInternal`) and Python (`on_internal`) runtimes call their hook for the same responses. `validateParams: false` skips the param check.
- `isProblem(error)` narrows to the registry's problems: after `error.problem.code === "credits.plan"`, `error.problem.params` is typed.

The wire document is RFC 9457 plus a few members:

```json
{
  "type": "https://errors.example.com/validation.failed",
  "title": "Validation failed",
  "status": 422,
  "instance": "urn:typedintl:example-api:request:req_01JD",
  "code": "validation.failed",
  "errors": [
    { "field": "email", "code": "auth.email_taken", "params": { "email": "taken@example.com" } }
  ],
  "requestId": "req_01JD",
  "retryable": false
}
```

A top-level problem (`problems.problem(code, params)`) has the same members, with its own `type`, `status`, `code` and `params` and no `errors`.

`instance` is `urn:typedintl:<name>:request:<requestId>`, with the registry name and the request id percent-encoded (`encodeURIComponent`), so it is a valid URN whatever they contain; the Go and Python runtimes build the same string. `requestId` and `instance` are sent when the `requestId` option returns an id, and every 5xx response has them: without an id, a `req_…` id is generated.

Headers:

- `Content-Type: application/problem+json`
- `Typedintl-Contract: example-api@1.0.0` (turn off with `contractHeader: false`)
- `Retry-After` when `retryAfter` is a non-negative integer (other values are dropped from the header and the body)

`detail` is sent only for codes with `safeDetails: true`, never for 5xx, and never empty: `detail: ""` is omitted. `title` is the registry's English developer title, or the code when the registry has none (an empty title counts as none). An optional param that is not set is omitted, and an optional list set to `[]` is sent as `[]`. The Go and Python generators (`gen errors --lang go|py`) follow the same rules, and a test renders the same problems in all three languages and compares the bodies, headers and `onInternal` calls.

Browsers hide non-safelisted headers from cross-origin scripts. If the client calls the API from another origin, expose the contract header so the client can report contract skew: `Access-Control-Expose-Headers: Typedintl-Contract`. With Hono, use `cors({ origin, exposeHeaders: ["Typedintl-Contract"] })`.

### Field-level conflicts

Report a conflict that belongs to one input, such as an email that is already registered or a username that is taken, as a field error inside a validation problem, not as a top-level `409`:

```ts group="guide"
// server/conflicts.ts
import { problems } from "./problems";

export function rejectTakenEmail(email: string): never {
  throw problems.validation([
    problems.field("email", "auth.email_taken", { email }),
  ]);
}
```

- **The form maps it to the field.** The response is `422 validation.failed` with `errors[]`, the same shape as a schema failure, so `errorClient.toFormErrors(problem)` and `applyRHFApiErrors` (see [Forms](#forms)) put "taken@example.com is already registered." under the email input, next to the client-side checks. A top-level problem has no field: the form can only show it as a banner, away from the input the user has to change.
- **No duplicate banner.** `validation.failed` has the `form` surface and a generic message ("Some fields need attention."), and its field errors carry the specific copy. A form that shows field errors does not also need a banner, so the user sees the reason once, where it applies.
- **The code keeps its own status.** `auth.email_taken` can still declare `status: 409` and `surface: "field"` in the registry; the HTTP status of the response is the one of `validation.failed` (422), and the code inside `errors[]` stays typed with its params.

A top-level `409` is right when the conflict is about the resource or the request as a whole and no input can fix it: an edit based on a stale version (optimistic locking, `If-Match` failed), an order that was already paid, an idempotency key reused with a different body, or a state transition that is no longer allowed. Show those as a toast or a screen, not on a field.

### Localizing responses on the server

The server sends codes and params, and typedintl clients render them. For clients that do not use typedintl, set `localize` to fill `title` and `detail` in the request locale. Pass an i18n object created with an [`errors` binding](#with-definei18n): `title` and `detail` come from `errors.<code>.title` and `errors.<code>.message` in the request locale (the default locale when the request has none or an unsupported one), and the response gets `Content-Language`. A function `(code, params, locale) => ({ title, detail })` works too. `Content-Language` is sent only for a well-formed language tag, so a raw request value cannot inject headers.

With Hono, register the handler once. `problemHandler` reads the request locale that `i18nMiddleware` set:

```ts group="guide"
// server/app.ts
import { Hono } from "hono";
import { defineI18n } from "@typedintl/core";
import { bindErrors, createProblems } from "@typedintl/core/errors";
import { i18nMiddleware, problemHandler } from "@typedintl/core/server/hono";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { apiErrors } from "../contract/errors";
import { errors } from "../locales/en/errors";

const i18n = defineI18n({
  locales: ["en"],
  messages: { errors },
  syntax: icuSyntax,
  errors: bindErrors(apiErrors),
});
const localized = createProblems(apiErrors, { localize: i18n });

export const app = new Hono();
app.use(i18nMiddleware(i18n));
// adds Content-Language when the problem was localized
app.onError(problemHandler(localized));
```

`problemHandler` also maps Hono's `HTTPException` 400, 404 and 413 to `request.malformed`, `request.not_found` and `request.body_too_large` when the registry has them.

## Frontend

```ts group="guide"
// client/errors.ts
import { createIntl } from "@typedintl/core";
import { createErrorClient } from "@typedintl/core/errors";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { apiErrors } from "../contract/errors";
import { errors as enErrors } from "../locales/en/errors";

export const intl = createIntl({
  defaultLocale: "en",
  locales: { en: { errors: enErrors } },
  syntax: icuSyntax,
});

export const errorClient = createErrorClient(apiErrors, { intl });

export async function buyCredits(): Promise<string | undefined> {
  const response = await fetch("/api/credits", { method: "POST" }).catch(
    (error: unknown) => error,
  );
  if (response instanceof Response && response.ok) return undefined;
  const problem = await errorClient.parse(response);
  if (errorClient.is(problem, "credits.insufficient")) {
    console.info(
      problem.params.required - problem.params.balance,
      "credits missing",
    );
  }
  const { title, message, supportText } = errorClient.present(problem);
  return [title, message, supportText].filter(Boolean).join(" ");
}
```

### Loading the registry on first use

A client takes a loader in place of the registry, so the registry (a large one is tens of kilobytes) stays out of the first load. The types come from the module:

```ts group="guide"
// client/lazy-errors.ts
import { createErrorClient } from "@typedintl/core/errors";
import { intl } from "./errors";

export const lazyErrors = createErrorClient(() => import("../contract/errors"), { intl });

export async function describe(response: Response): Promise<string> {
  const problem = await lazyErrors.parse(response); // waits for the registry
  return lazyErrors.present(problem).message;
}
```

The module is fetched on the first use of the client (`parse()`, `present()` and the other methods) or on `lazyErrors.preload()`, and shared by every client of a binding.

- `parse()` and `throwIfProblem()` wait for it. The synchronous methods (`from`, `message`, `present`, `toFormErrors`, `t`) give the generic copy until it arrives, and start the load. Await `preload()` first when the first message must be the real one.
- Every client has `ready` (`true` once the registry is loaded; always for a registry given as a value), `preload()` (resolves when the registry is loaded or failed to load; never rejects) and `subscribe(listener)` (a store subscription: it calls back once when the registry loads).
- The loader must resolve to a registry made by `defineErrors`: a clone, a JSON round trip or a spread copy fails the load. The module's `default` export is used when it is a registry, else its one registry export; a module with several, or none, fails the load, naming its exports.
- Reading `client.registry`, or a binding, never starts the load. A failed load is reported to `onIssue` as `registry-load-failed` and tried again by the next `parse()`, `throwIfProblem()` or `preload()`; synchronous calls and renders do not retry.
- The catalog must not import the registry's value either: check it [from the registry's type](#checking-a-catalog-without-importing-the-registry).

`parse()` accepts a `Response`, a thrown fetch error, a `ProblemError` or a parsed body, and returns one of three kinds:

| Kind       | When                                                         | Renders                                     |
| ---------- | ------------------------------------------------------------ | ------------------------------------------- |
| `known`    | The code is in the registry and every required param decoded | `errors.<code>.message` with formatted args |
| `degraded` | Registry code, but a required param is missing or ill-typed  | title `errors.<code>.title`, message from the generic copy |
| `unknown`  | The code is not in the registry (or there is none)           | `generic.<status>`, else `generic.client` / `server` / `network` |

`present()` titles a problem by its code's `title`, else by the generic title of its status. Its message never repeats the title: when the code's message cannot be shown, the generic copy stands in under the code's title, and when a title shows and no generic copy renders either, it is "Something went wrong.". Without a title to show, the registry title comes before that. `message()` gives one line without a title, so it still falls back to the title.

A message also falls back, never showing a raw `{x}` or `# items`, when it prints a value it does not have:

- an optional param that was not sent;
- the `{xCount}` of a list that was not sent;
- a context param the context lacks;
- a value a formatter returned `null` for.

A message that does not print the value is shown as usual.

`presentation.messageKey` names the catalog key the message came from, without the namespace: `<code>.message`, `<code>.title` or `generic.<status or class>.message`. `presentation.namespace` names the namespace. Both are absent for the registry title or the built-in fallback.

Copy that depends on the screen is a context param:

```ts
export const generic = {
  409: {
    title: "Changed since you opened it",
    message:
      "{unsavedWork, select, true {Your edits are kept. Save them before you refresh.} other {Refresh the page and try again.}}",
  },
};
```

`presentation.contextUsed` lists the context params whose value changes the shown message (here `["unsavedWork"]`), so a screen can tell that the message gives such advice. The client finds them by rendering the message with probe values, so it needs no declaration. It probes:

- each enum value and both booleans;
- `0`, `1` and `2` for a number;
- the current value of every param.

A string `select` case that the current value does not pick is not seen.

Decode rules: unknown extra params are dropped. Only problems the client decoded itself are trusted. A response body or a `ProblemError` payload shaped like a decoded problem (`kind: "known"`) is decoded again, and so is an object passed straight to `message()`, `present()` or `toFormErrors()`. An unknown enum value does not degrade; it is kept, reported through `onIssue`, and labeled with `errors.enums.<enum>._other`. A fetch `TypeError` becomes `network.offline`, `AbortError` becomes `network.aborted` (presented as `"silent"`), `TimeoutError` becomes `network.timeout`, and a 5xx that does not decode to a registry code becomes `internal.unexpected`. An empty or non-JSON error body (a proxy's HTML page, say) decodes like a body nothing reads: `unknown` with the response's status for a 4xx, `internal.unexpected` for a 5xx. `response.invalid` is only for an unreadable body on a status that is not an error. `supportText` (`errors.support` with `{id}`) is set when the person can only report the problem: 5xx, unknown and `internal.unexpected` problems, and a problem whose own message cannot be shown. The id is the request id, or a generated `c_…` reference.

`retryable` comes from the wire, else from the registry's default for the code. When neither applies (an unknown code, or a 5xx that did not decode), it is `true` only for 408, 425, 429, 502, 503 and 504. A `Retry-After` header (seconds or an HTTP date) fills `retryAfterSeconds` when the body has no `retryAfter`.

`errorClient.from(error)` on a `ProblemError` from `problems.problem()` in the same process (an SSR loader, an error boundary) decodes the document `toBody` would send, so it gives the same problem as the network response would: undeclared params dropped, `detail` only when allowed. A throwing `onIssue` or `supportId` callback never breaks decoding.

`onIssue` reports `unknown-code`, `invalid-params`, `unknown-enum-value`, `missing-message`, `contract-skew` (the server's `Typedintl-Contract` header differs from the client registry) and `invalid-context` (the `context` option did not give a context param).

`formatters` replaces the built-in formatter of a param type, so an error writes values as the rest of the app does: a 24-hour clock, minutes rounded, a fixed calendar. The replaceable types are `datetime`, `date`, `duration_seconds`, `money`, `bytes`, `currency` and `list`.

```ts nocheck
createErrorClient(apiErrors, {
  intl,
  timeZone: () => viewer.timeZone,
  formatters: {
    datetime: (value, { locale, timeZone }) =>
      new Intl.DateTimeFormat(locale, {
        dateStyle: "medium",
        timeStyle: "short",
        hourCycle: "h23",
        timeZone,
      }).format(new Date(value)),
  },
});
```

A formatter can return three things:

- a string, the text;
- `undefined` (or a throw), for the built-in formatter;
- `null`, to hide the value: a message that prints it falls back.

Only the object's own properties count. `timeZone` is a zone, or a function read for every message. The built-in formatters write a zone the runtime does not know in the viewer's; a replacement gets the zone as given.

Problems are plain JSON. `problemSerializer` carries a `ProblemError` across SSR boundaries, such as TanStack Start's `createSerializationAdapter` or Next server actions:

- A problem from `problems.problem()` serializes to the same sanitized document `toBody` sends: declared params only, `detail` only when allowed, and `internal.unexpected` when it cannot be encoded.
- A problem the client decoded serializes to its decoded fields, so it decodes to the same kind (`known`, `degraded` or `unknown`) on the other side.
- Any other `ProblemError` serializes to `internal.unexpected`.

The restored error holds that document as untrusted data. `errorClient.from(error)` decodes it through the registry again.

### With `defineI18n`

`bindErrors(registry, options?)` hands the registry and the `createErrorClient` options to [`defineI18n`](Core-Reference#definei18noptions). The default catalog's `errors` section is then checked against the registry at the `defineI18n` call (the same check as `errorMessages`), and the result carries the client:

```ts group="guide"
// client/i18n.ts
import { bindErrors } from "@typedintl/core/errors";
import { defineI18n } from "@typedintl/core/providers/react";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { apiErrors } from "../contract/errors";
import { errors } from "../locales/en/errors";

export const i18n = defineI18n({
  messages: { errors },
  syntax: icuSyntax,
  errors: bindErrors(apiErrors, { onIssue: (issue) => console.warn(issue) }),
});
export const { IntlProvider, useErrorClient } = i18n;
```

- `i18n.errors` is an error client bound to `i18n.intl`; it follows the active locale.
- `i18n.forLocale(locale).errors` is a client fixed to one locale, for emails and other server-side rendering.
- In React, `useErrorClient()` returns the client of the nearest `IntlProvider`'s instance. It re-renders on locale change and returns a new client then, so memoized presentations recompute:

```tsx group="guide"
// client/CheckoutError.tsx
import { useMemo } from "react";
import type { Problem } from "@typedintl/core/errors";
import type { apiErrors } from "../contract/errors";
import { useErrorClient } from "./i18n";

export function CheckoutError({
  problem,
}: {
  readonly problem: Problem<typeof apiErrors>;
}) {
  const errors = useErrorClient();
  const { title, message, supportText } = useMemo(
    () => errors.present(problem),
    [errors, problem],
  );
  return (
    <div role="alert">
      {title === undefined ? null : <strong>{title}</strong>}
      <p>{message}</p>
      {supportText === undefined ? null : <small>{supportText}</small>}
    </div>
  );
}
```

`bindErrors` takes a loader as well: `bindErrors(() => import("../contract/errors"))`. Every client of the binding shares the one load, and reading the binding does not start it. `useErrorClient()`:

- never suspends on a client render. It starts loading the messages of an error namespace value (`bindErrors(registry, { namespace })`) at mount and renders again when they arrive. On the server and during hydration it waits for an unloaded error namespace, as `useTranslations` does (on React 18 that throws an error that says to preload the namespace).
- does not load the registry at mount. It renders again when the registry arrives, so a component that only uses the client in an event handler causes no registry load.
- never causes a hydration mismatch: with a registry given as a loader, on the server and while the browser hydrates it renders the generic copy, loaded or not, and renders the real message right after hydration. A client a component kept from that render (in an event handler) gives real results afterwards.
- `useErrorClient({ suspense: true })` waits for the registry and the namespace messages (React 19, under `Suspense`; on React 18 it throws an error that names the option and React 19). Use it when the server-rendered HTML must hold the correct message. In Next.js, `getErrorClient()` waits for the load on the server, and `useErrorClient()` in a Client Component loads the error namespace's messages itself.

The client code is only bundled when you pass `errors`, so apps without an error contract do not pay for it.

### Reading the registry without a client

`errorFacts(registry, code)` and `isKnownCode(registry, code)` read the registry synchronously, from `@typedintl/core/errors/registry`, so an app does not build its own maps from the registry at load:

```ts group="guide"
// client/facts.ts
import { errorFacts, isKnownCode } from "@typedintl/core/errors/registry";
import { apiErrors } from "../contract/errors";

export function isRetryable(code: string): boolean {
  return isKnownCode(apiErrors, code) && (errorFacts(apiErrors, code)?.retryable ?? false);
}
```

`isKnownCode` narrows a string to the registry's codes. `errorFacts` answers `{ code, status, retryable, surface, origin, params, extensions }`, with the defaults filled in and typed per code from a registry defined `as const`, or `undefined` for a code the registry does not list. `extensions` holds the code-list fields kept for the code. Messages and titles are not part of it: they live in the catalog.

## Forms

`errorClient.toFormErrors(problem)` returns the `ApiErrorPayload` the form helpers already understand, plus `unmatched`. Field errors keep their registry code and JSON params, untranslated. Pass the client's registry-aware translator, `errorClient.t`, to the helpers: it formats params by their declared type on every render, so server errors re-translate when the locale changes.

```ts group="guide"
// client/signup.ts
import {
  applyRHFApiErrors,
  createZodV4ErrorMap,
  formatFieldError,
  tiError,
  type RHFSetErrorFn,
} from "@typedintl/core/forms";
import { z } from "zod";
import { apiErrors } from "../contract/errors";
import { errorClient } from "./errors";

// Client-side Zod issues map onto the same registry codes the server uses.
const errorMap = createZodV4ErrorMap({ registry: apiErrors });

export const signupSchema = z.object({
  email: z.email({ error: errorMap }),
  password: z.string().min(8, { error: errorMap }),
  plan: z.string().refine((plan) => plan !== "legacy", {
    params: tiError(apiErrors, "credits.plan_required", { plan: "pro" }),
    error: errorMap,
  }),
});

export async function submit(
  response: Response,
  setError: RHFSetErrorFn,
): Promise<void> {
  const problem = await errorClient.parse(response);
  applyRHFApiErrors(
    setError,
    errorClient.toFormErrors(problem, { fields: ["email", "password"] }),
  );
}

// In the component: formatFieldError(errors.email, errorClient.t)
export const renderFieldError = (
  error: Parameters<typeof formatFieldError>[0],
): string => formatFieldError(error, errorClient.t);
```

- `fieldMap` renames server paths. `fields` lists the form's fields, matched as whole-segment prefixes (`items` takes `items.0.name` and `items[0].name`). Errors for other paths go to `unmatched`, in order and with their paths, and the first of them also becomes the form-level error for the banner. `toFormErrors<SignupValues>(problem, { fields: ["email"] })` checks the names against the form's values type.
- `createZodV4ErrorMap({ registry })` and `problems.validation(issues)` share one table (`too_small` on a string becomes `validation.min_length { min, unit }`, an exclusive number bound (`gt`, `lt`) `validation.greater_than` / `less_than`, a date bound `validation.min_date` / `max_date`, `invalid_format` becomes `validation.format { format }`, and so on; the full table is in the [reference](Errors-Reference#mapissuetocodeissue-iscode)), so a client that skipped validation gets the same codes from the server. Client and server messages live under `errors.validation.*`; there is no separate `validation.*` namespace.
- `tiError(registry, code, params)` types a refinement's code and params from the registry.
- A plain `intl.t` also finds `errors.<code>.message`, which is enough for messages whose params are numbers and strings.

## Sharing the contract

- **Monorepo or package**: export the registry module (`contract/errors.ts`) and import it on both sides.
- **JSON for other repos and languages**: `typedintl gen errors --lang json --registry contract/errors.ts --out errors.registry.json` writes the canonical projection (sorted keys and sets in code-unit order, defaults filled in, transport codes included) against the JSON Schema `typedintl/errors-registry@1` shipped in `@typedintl/core/schema/errors-registry-1.json`. Add `--public` to strip descriptions, owners, extensions, codes marked `"visibility": "internal"` (and the domains and enums only they use), deprecation and retirement reasons, and `replacedBy` links to internal codes, for example to serve `/.well-known/errors.registry.json`. `toRegistryJson()` does the same at runtime.
- **JSON-first projects** (another language owns the registry): TypeScript cannot import JSON with literal types, so generate a data module:

```sh
typedintl gen errors --lang ts --registry ./errors.registry.json --out src/errors.registry.ts
```

The output is `export const apiErrors = defineErrors({ …registry json… } as const)` and its type, nothing else: no switches and no per-code functions. The registry is validated first and nothing is written when it has issues.

The module is compact: one code per line, importing `defineErrors` from `@typedintl/core/errors/registry`, with only what the runtime reads. It leaves out defaults (`params: {}`, `retryable: false`, `safeDetails: false`, the `server` origin, the `toast` surface), `since`, `description`, `deprecated`, domain owners, retired reasons and the transport codes `defineErrors` adds itself; `errorFacts(registry, code)` gives the defaults back. Each code's `title` stays, so a TypeScript server sends the same problem titles. `--no-titles` drops them as well, and the message then comes from the catalog or the code. For a registry of about 1,100 codes the source is about 70% smaller than the JSON form (96 KB against 316 KB, or 65 KB with `--no-titles`). Types are inferred from the literal. `--lang json`, `go` and `py` keep every field.

### Vendoring the contract in another repository

When the registry lives in another repository (a polyrepo, or a Go or Python backend), vendor a copy and pin it with a lock file. `typedintl contract pull` reads the registry from a path, an `https://` URL (for example the backend's `/.well-known/errors.registry.json`) or a git repository, validates it, writes it to `errors.registry.json`, generates the files you ask for and writes `errors.registry.lock.json`:

```sh
typedintl contract pull \
  --from git+https://github.com/acme/api.git#contract/errors.registry.json \
  --gen ts:src/errors.registry.ts
```

`--gen ts:src/errors.registry.ts,no-titles` writes the module without titles; the lock records the option, so `contract check` regenerates the file the same way. A Go or Python service generates its code the same way: `--gen go:internal/apierrors/errors_gen.go,package=apierrors` writes the Go package (registry file plus runtime files) and `--gen py:app/api_errors.py` the Python module. The lock records every `--gen` target and the hash of every file it generated, so `contract check` also catches stale Go and Python output.

**`errors.registry.lock.json`**

```json
{
  "source": "git+https://github.com/acme/api.git#contract/errors.registry.json",
  "name": "shop-api",
  "version": "1.3.0",
  "sha256": "9f2c…",
  "targets": [{ "lang": "ts", "out": "src/errors.registry.ts" }],
  "generated": { "src/errors.registry.ts": "sha256:4b1a…" }
}
```

Commit all three files. `sha256` is the contract hash (`registryHash`): the registry's canonical JSON (keys and sets sorted in code-unit order, independent of the machine's locale; defaults filled in) without documentation (`title`, `description` at every depth, domain `owner`, `extensions`), so it changes exactly when the wire contract does. The generated Go, Python and TypeScript files carry the same hash in their `Contract:` header. To update, run `typedintl contract pull` again: without `--from` it reads the source from the lock. Use `#<tag>:<path>` to pin a git tag, for example `#v1.3.0:contract/errors.registry.json`. Git sources need `git` on the `PATH`. Paths must stay inside the workspace root unless you pass `--allow-outside-root`, and no output is ever written through a symlink. HTTPS fetches follow redirects only to `https`, stop at 10 MB and time out after 30 seconds.

`typedintl contract check` is the CI gate on the consumer side. It fails (exit 1) when the vendored file no longer matches the lock (edited by hand), when a file one of the lock's `targets` generates is missing, stale or edited, or the lock's `generated` list does not match what the targets produce, and when the source's contract hash has moved on with a classified change or a new version (documentation-only differences are listed as information and do not fail, and an upstream that only reorders sets or keys is not drift). The source is `--against <source>`, or the lock's `source` when that is a local path that exists. Network sources (`https://`, `git+https://`) are never fetched implicitly, so pass them with `--against`:

```sh
typedintl contract check --format github
typedintl contract check --against https://api.example.com/.well-known/errors.registry.json
```

Without `contract`, `typedintl gen errors --check --out <file>` does the same check for one generated file: it writes nothing and exits 1 when the file (or, for Go, a runtime file next to it) is missing or differs from what would be generated.

`examples/api-contract` runs `contract pull --from src/errors.ts` to write its JSON and lock, and `contract check` (which compares with `src/errors.ts`, the lock's source) in `pnpm check`. `examples/go-api` pulls that JSON with `--gen go:…` and runs `contract check` too.

## Versioning

The registry `version` is semver. `typedintl contract diff <old> <new>` classifies every change:

| Change                                                                                                                                                                                                                                                                                                     | Class         |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| Add a code, an optional param or list-item field, an enum or enum value, a surface or a domain; deprecate a code; change a code's `surface` (except away from `field`)                                                                                                                                     | minor         |
| Change `title`, `description`, `retryable`, `safeDetails` or `since`, a param or list-item field description, a retired code's `since` or `reason`, a domain owner, `extensions`                                                                                                                           | patch         |
| Add a required param or item field, flip a param's optionality, change a param type, status or origin, change `surface` away from `field` (its field error constructors disappear), remove a param, item field, enum value or surface, retire a code, remove a code without retiring it, change `typeBase` | **major**     |
| Rename a code (a code disappears and an identical one appears), reuse a retired code, remove a code from `retired`                                                                                                                                                                                         | **forbidden** |

Run it in the backend's CI against the base branch, with `--require-bump` so a release whose version bump is smaller than its changes fails:

```sh
git show origin/main:errors.registry.json > base.registry.json
typedintl contract diff base.registry.json errors.registry.json --require-bump --format github
```

Forbidden changes always fail. Before 1.0.0, a minor bump covers major changes and a patch bump covers minor ones.

**Version skew.** Minor changes are safe for older clients: new codes decode as `unknown` (generic copy plus `onIssue`), new optional params are ignored and new enum values use `_other`. A required param made optional is major because an older client would degrade a problem without it. When a server is rolled back, only major changes can hurt, and they surface as `degraded` problems, not as values that lie about their type. A server that sends the `Typedintl-Contract` header lets the client report `onIssue({ kind: "contract-skew", server, client })`.

### Adopting a code-list v3 registry

A `code-list-v3` registry has a numeric schema `"version": 3` and lists its codes as `{ code, ... }` objects (often named `registry.public.json`). `typedintl import-registry` converts one into a typedintl registry, so you can adopt the contract without rewriting it:

```sh
typedintl import-registry --from code-list-v3 contracts/registry/errors/registry.public.json \
  --name shop-api --contract-version 3.0.0 --out errors.registry.json
```

- Codes, statuses, surfaces, `retryable`, `safeDetails`, titles, deprecations, domains, enums and every param type map one to one. Optional params stay optional and everything else becomes required.
- Surfaces the input uses beyond the declared ones (`checkout`, `media`) are declared in `surfaces`.
- `origin: "auth"` becomes `server`, with the original kept in `extensions["x-code-list"].origin`. Client codes drop their `status: 0`.
- `since` keeps its month format (`"2026-10"`). Retired codes (plain strings) become `{ code }`.
- `legacyNumericCodes` and `detail` templates move to `extensions["x-code-list"]`, keyed by code, for a legacy envelope adapter. Unknown fields are kept there too, with a warning.
- Param types with no typedintl equivalent become `string`, with the original kept in `extensions["x-code-list"].paramTypes[code][param]`. `uuid`, `ulid`, `email`, `url` and `uri` map silently; any other type is reported as a warning.
- `"version": 3` is the schema version. The contract version is `--contract-version`, else the registry's `contractVersion` field, else `registryVersion`, else `1.0.0` with a warning (then every import looks like `1.0.0` and `contract diff --require-bump` cannot see a bump). Without `--name` or a `name` field, the contract is called `errors`.

The result is validated before it is written. Then generate TypeScript with `gen errors --lang ts`, point `errors.registry` at it in `typedintl.config.ts`, and gate later changes with `contract diff --require-bump`.

`contract pull`, `contract check` and `contract diff` also read a `code-list-v3` registry directly. `--from-format` sets the format of `--from`, `--against` and the diff inputs: `auto` (the default) converts a registry whose `"version"` is the number `3`, `typedintl` never converts, and `code-list-v3` always does (and fails on anything else). A pull from such a source records `"sourceFormat": "code-list-v3"` in the lock, and the vendored file is the converted, canonical registry:

```sh
typedintl contract pull --from-format code-list-v3 \
  --from git+https://github.com/acme/api.git#contracts/registry.public.json \
  --gen ts:src/errors.registry.ts
```

## Checking catalogs in CI

`errorMessages` checks TypeScript catalogs while you type. `typedintl check` runs the same core rules on every locale, including JSON catalogs, once the registry is in the config:

```ts group="guide"
// typedintl.config.ts
import { defineConfig } from "@typedintl/core/config";

export default defineConfig({
  locales: ["en", "de"],
  syntax: "icu",
  catalogs: "src/locales/{locale}/{namespace}.ts",
  // or a .json registry; namespace defaults to "errors"
  errors: { registry: "contract/errors.ts" },
});
```

A TypeScript registry is imported with Node's type stripping, like the config. The `errors` section is then matched against the registry instead of the source: `errors.<code>.{message,title,action}`, `errors.enums.*`, `errors.generic.<class or status>.{message,title}` and `errors.support` are never reported as unused (`message(problem)` looks them up by code), so `ignoreUnused: ["errors.*"]` is no longer needed. The rules:

`errors.namespace` takes a list too, and `errors` takes a list of `{ registry, namespace }` for a project that renders the errors of several APIs. `typedintl check` checks every registry against its namespaces. A message missing from all of them is reported under the first. A key a later namespace repeats is reported, since it is never shown. A namespace shared by two registries is orphaned only where neither knows a key. A `.ts` registry may be a client wrapper that adds context params (see [Context params](#context-params)).

| Rule                              | Default | Reports                                                                                     |
| --------------------------------- | ------- | ------------------------------------------------------------------------------------------- |
| `error-message-missing`           | error   | A code (transport codes excepted) without `errors.<code>.message` in a locale.              |
| `error-message-orphan`            | warning | A message for a code that is not in the registry, a key other than message/title/action, a malformed `generic.*` key (a string at `generic.client` is told to move under `.message`), or a key an earlier namespace already holds. |
| `error-param-undeclared`          | error   | A message that uses a `{param}` its code does not declare.                                  |
| `error-param-optional-in-message` | error   | A message that uses an optional param (it may be absent at runtime).                        |
| `error-param-type-mismatch`       | error   | A placeholder formatted in a way its param type does not allow (table below).               |
| `error-enum-label-missing`        | error   | An enum that a locale's messages print without `errors.enums.<enum>.<value>` there.         |
| `error-registry-invalid`          | error   | The registry cannot be loaded or fails validation; the other error rules are skipped.       |
| `error-generic-missing`           | warning | `errors.generic.client.message`, `.server.message`, `.network.message` or `errors.support` missing in a locale. |
| `error-title-has-params`          | error   | A `title`, `action` or generic copy with a placeholder other than a context param (they render without code params). |
| `error-action-parity`             | error   | An `action` that exists in a locale but not in the default locale.                          |

When the default locale has a message and another locale lacks it, `missing-key` reports it, as for any key.

`typedintl check --render-errors` goes one step further: it renders every code in every locale through the real runtime (your catalogs, `createIntl` and `createErrorClient`), with a sample value for each param synthesized from its type, and reports `error-render-failed` for a message (or title or action) that throws, renders empty, keeps a `{placeholder}` or renders its own key. The examples run it in `pnpm check`.

`error-param-type-mismatch` checks how each ICU argument is formatted against the declared type of its param. Only numbers and strings reach a message as raw values. Every other type arrives as a string typedintl already formatted for the locale (an enum label, a list, a date, an amount of money), so it only fits a plain `{x}`:

| Param type                                                                           | Allowed in a message                                            |
| ------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `integer`, `number`                                                                  | `{n}`, `{n, number}`, `{n, plural, …}`, `{n, selectordinal, …}` |
| `string`                                                                             | `{s}`, `{s, select, …}`                                         |
| `boolean`                                                                            | `{b, select, true {…} false {…} other {…}}`                     |
| `enum`, `list`, `datetime`, `date`, `duration_seconds`, `money`, `bytes`, `currency` | `{x}`                                                           |

So `{total, number}` on a `money` param, `{at, date}` on a `datetime` and `{name, plural, …}` on a `string` are errors.

A `select` on an enum param is allowed (it sees the wire value). `typedintl check` reports a case that is not a value of the enum, or a boolean's `true`, `false` or `other`, in code messages and generic copy alike, and a message that both prints an enum param and selects on it.
