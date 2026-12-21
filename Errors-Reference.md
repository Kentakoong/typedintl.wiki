Turn raw API errors (RFC 9457 problem details, GraphQL, gRPC-Web and Connect, tRPC, or your own `{ code }` bodies) into translated messages, field errors and toast-ready values. The resolver is pure and never throws. Guide: [API errors](Integrating-with-API-Errors), which also explains the message-key convention and how resolution works.

APIs you own can declare their errors in a typed registry instead: see [Error contract](#error-contract) below and the [error contract guide](Error-Contract).

```ts
import {
  createErrorResolver,
  structuredCodeAdapter,
  rfc9457Adapter,
  createRfc9457Adapter,
  graphqlAdapter,
  grpcWebAdapter,
  trpcZodAdapter,
  bytes,
  money,
  type ErrorResolver,
  type ErrorWireAdapter,
  type VerifyErrorMessages,
} from "@typedintl/core/errors";
```

## `createErrorResolver(options)`

```typescript
function createErrorResolver(
  options: CreateErrorResolverOptions,
): ErrorResolver;
```

Adapters are tried in order and the first non-empty normalized error wins. Unknown shapes resolve to `{ code: "unknown", message: "" }`, or to `<namespace>.unknown` when that key is translated.

| Option               | Type                                                                                          | Default    | Description                                                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `intl`               | `IntlInstance`                                                                                | required   | Instance used to translate messages and read the active locale. Resolution follows `intl.getLocale()` at call time.                      |
| `adapters`           | `readonly ErrorWireAdapter[]`                                                                 | required   | Wire adapters, tried in order. Put specific shapes first and `structuredCodeAdapter` last.                                               |
| `namespace`          | `string`                                                                                      | `"errors"` | Catalog namespace holding error messages. `""` for none.                                                                                 |
| `allowServerMessage` | `boolean`                                                                                     | `false`    | Fall back to the server-supplied message when no translation matches. Keep it off unless the server is trusted to localize and sanitize. |
| `onIssue`            | `(issue: ErrorResolverIssue) => void`                                                         | none       | Diagnostics: `missing-param`, `missing-translation` (the `unknown` fallback was used) and `unrecognized-error`. A throwing callback is ignored. |
| `paramFormatters`    | `Record<string, (value, locale, params) => unknown>`                                          | none       | Per-param formatters applied before interpolation, keyed by param name.                                                                  |
| `contextParams`      | `Record<string, unknown> \| (error: NormalizedError) => Record<string, unknown> \| undefined` | none       | Extra params merged over wire params.                                                                                                    |

```ts
import { createIntl } from "@typedintl/core";
import { createErrorResolver, structuredCodeAdapter } from "@typedintl/core/errors";

const en = {
  errors: {
    unknown: "Something went wrong.",
    auth: { expired: "Your session expired {minutes} minutes ago." },
    http: { "404": "Not found." },
  },
} as const;

const resolver = createErrorResolver({
  intl: createIntl({ defaultLocale: "en", locales: { en } }),
  adapters: [structuredCodeAdapter],
});

resolver.resolve({ code: "auth.expired", params: { minutes: 5 } }).message; // "Your session expired 5 minutes ago."
resolver.resolve({ status: 404 }).key; // "errors.http.404"
```

### `ErrorResolver`

| Method               | Returns                                                                                                                                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `resolve(raw)`       | `ResolvedError`: `{ message, code, key, status?, requestId?, supportId?, fields }`. `code` is `"unknown"` when none was found; `key` is the catalog key that produced `message` (`""` for server messages or no match). |
| `resolveFields(raw)` | `readonly ResolvedFieldError[]`: `{ path, dotPath, bracketPath, label?, code?, message, key }`. `label` comes from the catalog's `fields.<path>` entry.                                                                 |
| `toToastError(raw)`  | `ToastError`: `resolve()` without `fields`; for a validation failure the first field's message, code and key, plus `field`.                                                                                             |

## Wire adapters

| Adapter                             | Recognizes                                                                                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `rfc9457Adapter`                    | RFC 9457 `application/problem+json` (`type`, `title`, `status`, `detail`, `invalid-params`); extension members become params.              |
| `createRfc9457Adapter({ typeMap })` | The same, with `typeMap: Record<string, string>` pinning exact problem `type` URIs to codes (checked first).                               |
| `graphqlAdapter`                    | `{ errors: [{ message, extensions: { code, params, fields, status } }] }`.                                                                 |
| `grpcWebAdapter`                    | gRPC-Web and Connect errors with `ErrorInfo`, `RequestInfo` and `BadRequest.FieldViolation` details. In an error client, see below.       |
| `trpcZodAdapter`                    | tRPC client errors and Zod, Valibot or Standard Schema `issues`.                                                                           |
| `structuredCodeAdapter`             | `{ code, domain?, params?, fields?, status?, message?, requestId?, supportId? }`. Also accepts a body with only `status`, so list it last. |

A custom adapter is an object `{ name?, parse(rawError: unknown, context?: ErrorAdapterContext): NormalizedError | undefined }`. `parse` gets the raw, untrusted value and must validate it; return `undefined` so the next adapter can try. A throwing adapter is skipped. `context` is `{ registry }` when an [error client](#createerrorclientregistry-options) calls the adapter (the declared param types, for wire formats whose params are strings) and `undefined` in the resolver.

In an error client, `grpcWebAdapter` uses that context: `ErrorInfo.metadata` is a string map, so the canonical numeric strings (`"3"`, not `"03"` or `"1e3"`) of `integer`, `number`, `durationSeconds` and `bytes` params and `"true"` / `"false"` of `boolean` params become numbers and booleans, and a `reason` that is not a registry code resolves as `<domain>.<reason in lower case>` when that is one. Other values stay as sent, for the registry to check.

### `NormalizedError`

| Field               | Type                              | Description                                          |
| ------------------- | --------------------------------- | ---------------------------------------------------- |
| `code`              | `string`                          | Machine-readable code, e.g. `"auth.expired"`.        |
| `domain`            | `string`                          | Scopes the code, e.g. `"auth"`.                      |
| `status`            | `number`                          | HTTP status; used for `http.<status>` fallback keys. |
| `params`            | `Record<string, unknown>`         | Interpolation params.                                |
| `fields`            | `readonly NormalizedFieldError[]` | Field errors: `{ path, code?, message?, params? }`.  |
| `serverMessage`     | `string`                          | Raw message, used only with `allowServerMessage`.    |
| `requestId`         | `string`                          | Request correlation id.                              |
| `supportId`         | `string`                          | Support reference id to show to end users.           |
| `retryable`         | `boolean`                         | Wire `retryable`, if any (RFC 9457 adapter).         |
| `retryAfterSeconds` | `number`                          | Wire `retryAfter`, if any (RFC 9457 adapter).        |
| `instance`          | `string`                          | Problem `instance`, if any.                          |
| `detail`            | `string`                          | Problem `detail`, if any.                            |

## Param formatters

`ParamFormatterFn = (value: unknown, locale: string, params: Record<string, unknown>) => unknown`. Each returns its input unchanged when it cannot format it.

| Formatter      | Input                                                                                 | Output (en)                                    |
| -------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `bytes`        | A byte count (number or numeric string).                                              | `1536` becomes "1.5 kB"                        |
| `money`        | Minor units with a sibling `currency` param, or `{ minorUnits \| amount, currency }`. | `1999` + `USD` becomes "$19.99"                |
| `plainDate`    | `YYYY-MM-DD`, `Date` or epoch, anchored at UTC so it never shifts a day. Written in the locale's own calendar and digits (a Thai date shows the Buddhist year). | "Jan 31, 2026"                                 |
| `datetime`     | A date and time in the system time zone.                                              | "Jan 31, 2026, 3:30 PM" (varies with the zone) |
| `duration`     | Seconds, or an `Intl.DurationFormat` object (plain seconds without support).          | A localized duration                           |
| `list`         | An iterable.                                                                          | "a, b, and c"                                  |
| `currencyName` | An ISO 4217 code.                                                                     | `USD` becomes "US Dollar"                      |

```ts
import { createIntl } from "@typedintl/core";
import {
  bytes,
  createErrorResolver,
  structuredCodeAdapter,
} from "@typedintl/core/errors";

const en = {
  errors: {
    unknown: "?",
    upload: { too_large: "Files over {limit} are not allowed." },
  },
} as const;
const resolver = createErrorResolver({
  intl: createIntl({ defaultLocale: "en", locales: { en } }),
  adapters: [structuredCodeAdapter],
  paramFormatters: { limit: bytes },
});
resolver.resolve({ code: "upload.too_large", params: { limit: 1_572_864 } })
  .message; // "Files over 1.5 MB are not allowed."
```

## `VerifyErrorMessages<TCatalog, TMessages, TNamespace?, TSyntaxId?>`

A compile-time check that the catalog translates every error code in `TMessages` and that each message only uses placeholders from its contract. It resolves to `true` or to the list of problems.

```ts
import type { VerifyErrorMessages } from "@typedintl/core/errors";

const en = {
  errors: {
    auth: { expired: "Your session expired {minutes} minutes ago." },
    unknown: "Oops.",
  },
} as const;

const covered: VerifyErrorMessages<
  typeof en,
  { "auth.expired": { minutes: number } }
> = true;
```

Placeholders are read with the registered syntax (or the fourth type argument, e.g. `"icu"`). To run the same check in CI against plain JSON catalogs, see [API errors](Integrating-with-API-Errors#check-that-the-catalog-covers-every-code).

## Error contract

A registry of every code an API returns, shared by server, client and catalog. Guide: [Error contract](Error-Contract).

```ts
import {
  defineErrors,
  p,
  validationCodes,
  createProblems,
  createErrorClient,
  bindErrors,
  errorMessages,
  problemSerializer,
  ProblemError,
  validateRegistry,
  toRegistryJson,
  type CodeOf,
  type ParamsOf,
  type MessageArgsOf,
  type Problem,
} from "@typedintl/core/errors";
```

### The registry module

A registry module (the file that calls `defineErrors`) imports from the light entry `@typedintl/core/errors/registry`, which carries no error client, problem factory, resolver or validator:

```ts
import {
  defineErrors,
  p,
  validationCodes,
  errorFacts,
  isKnownCode,
  codeFromLegacyNumber,
  codeListField,
} from "@typedintl/core/errors/registry";
```

It exports `defineErrors`, `p`, `validationCodes`, `TRANSPORT_CODES`, `errorFacts`, `isKnownCode`, `codeFromLegacyNumber`, `codeListField` and the registry types (`ErrorRegistry`, `CodeOf`, `ParamsOf` and the rest of [Type utilities](#type-utilities)). `@typedintl/core/errors` re-exports all of it, so either path works; the light one keeps the client out of a first load that only needs the registry's data, and out of what a dev server or Node loads for the module.

`defineErrors` does no work when the module loads. It marks the object and builds `codes` (the transport codes and the `extends` merge), `enums`, `surfaces`, `domains` and `retired` the first time each is read, and every reader (`registry.codes`, spread, JSON, `toRegistryJson`) sees the same registry. A registry may be frozen or sealed (`Object.freeze(registry)`, an immutable-state library's deep freeze) before or after it is first read.

### `isKnownCode(registry, code)`, `errorFacts(registry, code)`

```typescript
function isKnownCode<R extends ErrorRegistry>(registry: R, code: string): code is CodeOf<R>;
function errorFacts<R extends ErrorRegistry, const C extends string>(
  registry: R,
  code: C,
): ErrorFactsOf<R, C> | undefined;
```

`isKnownCode` narrows a string, such as the `code` of a response body, to the registry's codes (its own, its `extends` and the transport codes). `errorFacts` answers synchronously, without an error client: `{ code, status, retryable, surface, origin, params, extensions }`, or `undefined` for a code the registry does not list. The defaults are filled in (`retryable: false`, `surface: "toast"`, `origin: "server"`, `params: {}`), and `extensions` holds the code-list fields kept for the code. A registry defined `as const` types each field per code. Messages, titles and domains are not part of it: they live in the catalog and the client.

```ts
// api-errors.ts
import { defineErrors } from "@typedintl/core/errors/registry";

export const apiErrors = defineErrors({
  name: "shop-api",
  version: "1.0.0",
  domains: ["cart"],
  codes: { "cart.empty": { status: 409 } },
});

// status.ts
import { errorFacts, isKnownCode } from "@typedintl/core/errors/registry";
import { apiErrors } from "./api-errors";

function statusOf(code: string): number | undefined {
  return isKnownCode(apiErrors, code) ? errorFacts(apiErrors, code)?.status : undefined;
}
```

### `defineErrors(registry, options?)`

```typescript
function defineErrors<const R extends RegistryInput>(
  registry: R & ValidateRegistry<R>,
  options?: { readonly validate?: false },
): DefinedRegistry<R>;
```

Returns the registry with `extends` presets and the transport codes (`network.offline`, `network.timeout`, `network.aborted`, `response.invalid`, `internal.unexpected`) merged in. At the offending code, these are type errors: the code pattern (lowercase segments that start with a letter, 2 to 4 of them), the declared domain, reserved segments, retired reuse, a missing `status`, a `surface` outside `surfaces` and a `p.object()` param outside a list. In development (`process.env.NODE_ENV` is not `"production"`), the whole registry, including the no-prefix rule, is validated at runtime, the first time an error client or problem factory is made from it, and an invalid one throws a `TypeError`. (A registry a client loads on first use is checked when it loads; `onIssue` reports a failure as `registry-load-failed`.) `validate: false` skips that. Production builds drop the validator, and a browser without a bundler skips it, because there is no `process`. Call `assertValidRegistry(registry)` to validate explicitly; `typedintl check` and `typedintl gen errors` report the same issues, including parents that disagree.

`context: { name: p.string(), … }` declares context params: values the client fills in (the `context` option) and a server never sends. Every message, title, action, generic message and support text may use them. They are not part of the contract hash. A registry with `extends: [one]` and no `extensions` of its own keeps that one's `extensions`, so a client wrapper of a pulled registry projects like the server's.

| Field        | Type                                         | Default                                  | Description                                                                                             |
| ------------ | -------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `name`       | `string`                                     | required                                 | Contract id, sent as `Typedintl-Contract: <name>@<version>`; matches `^[A-Za-z0-9@][A-Za-z0-9@._/-]*$`. |
| `version`    | `string`                                     | required                                 | Semver of the contract.                                                                                 |
| `domains`    | `(string \| { id, owner?, description? })[]` | required                                 | First segments codes may use.                                                                           |
| `codes`      | `Record<code, CodeDef>`                      | required                                 | See below.                                                                                              |
| `typeBase`   | `string`                                     | `"urn:typedintl:"` (in `createProblems`) | Problem `type` is `typeBase + code`; an absolute URI.                                                   |
| `surfaces`   | `string[]`                                   | `["toast", "field", "form", "screen"]`   | Closed set of surfaces.                                                                                 |
| `enums`      | `Record<name, string[]>`                     | `{}`                                     | Values of `p.enum(name)` params.                                                                        |
| `extends`    | `ErrorRegistry[]`                            | `[]`                                     | Presets to merge, e.g. `[validationCodes]`. Own codes and enums win; among parents, the first wins.     |
| `retired`    | `{ code, since?, reason? }[]`                | `[]`                                     | Codes that can never be defined again.                                                                  |
| `extensions` | `Record<string, unknown>`                    | none                                     | Vendor fields, passed through.                                                                          |

`CodeDef`: `status` (required unless `origin: "client"`), `surface` (`"toast"`), `origin` (`"server"`), `retryable` (`false`), `safeDetails` (`false`), `params` (`{}`), `title`, `description`, `since`, `visibility` (`"public" | "internal"`) and `deprecated: { since?, replacedBy?, reason? }`. An `"internal"` code is stripped from the public projection and never goes on the wire: a server problem with one, or with a field that has one, is sent as `internal.unexpected` and reported to `onInternal` (in-process decoding of such a `ProblemError` gives `internal.unexpected` too).

When two `extends` parents define the same code or enum differently, the first parent's definition is used, in the types and at runtime, and the development-time validation reports the collision (`extends.<i>.codes.<code>`). The same definition inherited through several parents (a shared base) is not a collision.

`codeFromLegacyNumber(registry, n)` and `codeListField(registry, code, field)` from `@typedintl/core/errors/registry` read what `import-registry` keeps in `extensions["x-code-list"]`: a legacy number's code, and a code's `sessionEffect`, original `origin` or any other kept field. They are typed from a registry defined `as const`, such as the `--gen ts` module. `defineErrors` keeps the literal type of `extensions`.

### `p`

`p.integer()`, `p.number()`, `p.string()`, `p.boolean()`, `p.datetime()`, `p.date()`, `p.durationSeconds()`, `p.money()`, `p.bytes()`, `p.currency()`, `p.enum(name)`, `p.list(of)` and `p.object(fields)` (list items only). Each returns plain data plus an `.optional()` modifier; params are required by default. JSON registries write the same data: `{ "type": "integer" }`, `{ "type": "enum", "enum": "unit", "optional": true }`. The wire encoding of every type is in the [guide](Error-Contract#param-types).

### `validationCodes`

Preset registry: `validation.failed` (form), `validation.required`, `validation.min { min }`, `validation.max { max }`, `validation.greater_than { min }`, `validation.less_than { max }` (exclusive bounds; `number`), `validation.min_date { min }`, `validation.max_date { max }` (`datetime`), `validation.min_length { min, unit? }`, `validation.max_length { max, unit? }`, `validation.length { length, unit? }`, `validation.one_of { values }`, `validation.format { format }`, `validation.type { expected }` (all 422, origin `both`), plus `request.malformed` (400), `request.not_found` (404) and `request.body_too_large { limit? }` (413). `unit` is the enum `length_unit: ["characters", "items"]`. A catalog checked with `errorMessages` needs a message for every one of them.

### `TRANSPORT_CODES`

The transport codes `defineErrors` merges into every registry (`network.offline`, `network.timeout`, `network.aborted`, `response.invalid`, `internal.unexpected`), as plain data. Their messages are optional: they fall back to `generic.*`.

### Type utilities

| Type                                  | Resolves to                                                                                                                                                   |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CodeOf<R>`                           | Every code, including presets and transport codes.                                                                                                            |
| `ParamsOf<R, C>`                      | Decoded params: JSON-native, required keys required, enums widened with unknown strings.                                                                      |
| `ParamsInputOf<R, C>`                 | Params a server passes: strict enum values, `DateTimeString \| Date` for `datetime`, `PlainDateString` for `date`, `CurrencyCode` (uppercase) for `currency`. |
| `MessageArgsOf<R, C>`                 | What the message sees: required params only (plus `xCount` for each list `x`, plus context params); numbers stay numbers, booleans `"true" \| "false"`, the rest strings. |
| `MessageParamDefsOf<R, C>`            | A code's params as a message sees them: its params plus the list counts.                                                                                       |
| `ContextDefsOf<R>`, `ContextNameOf<R>` | The registry's context param definitions and names.                                                                                                          |
| `ContextInputOf<R>`, `HasContext<R>`  | The values the `context` option takes; `true` when the registry declares context params.                                                                       |
| `ErrorParamText`                      | What a `formatters` entry returns: a string, `undefined` (the built-in formatter) or `null` (hide the value).                                                 |
| `FieldCodeOf<R>`                      | Codes whose surface is `"field"`.                                                                                                                             |
| `SurfaceOf<R, C?>`, `OriginOf<R, C?>` | The declared surface (`"toast"`) and origin (`"server"`).                                                                                                     |
| `ServerCodeOf<R>`                     | Codes a server may send (origin `"server"` or `"both"`): what `problem()` and `field()` accept.                                                               |
| `HasRequiredParams<R, C>`             | `true` when code `C` has a required param.                                                                                                                    |
| `ServerProblemOf<R>`                  | The problems `problem()` creates, a union narrowed by `code`.                                                                                                 |
| `FieldProblemOf<R>`                   | The field problems `field()` creates; the type of `options.fields`.                                                                                           |
| `ExcessErrorKeys<R, T>`               | Keys of catalog section `T` that registry `R` does not know (stale or misspelled).                                                                            |
| `CreateErrorClientOptions<R>`, `ErrorClientBaseOptions<R>` | The options of `createErrorClient`: the base options plus `context`. A generic helper that extends them extends `ErrorClientBaseOptions<R>`. |
| `ErrorFactsOf<R, C>`, `ErrorFacts<R, C>`, `AnyErrorFacts<R>` | The result of `errorFacts`: exact for a listed code, general for any other string. |
| `RegistryLoader`, `RegistrySourceOf<S>`                | A loader (`() => import("./api-errors")`) and the registry a `createErrorClient` or `bindErrors` source gives. |
| `LegacyNumberCode`, `CodeListFieldName`, `CodeListFieldValue`, `RegistryWithExtensions` | Types of `codeFromLegacyNumber` and `codeListField`. |

### `validateRegistry(input)`, `assertValidRegistry(input)`

`validateRegistry` returns `{ path, message }[]` for an untrusted registry object (JSON): shape, the `name` pattern, an absolute-URI `typeBase`, naming, declared domains, reserved segments, the no-prefix rule, retired reuse, deprecations (`replacedBy` names another code that is not retired, and never an internal code for a public one), param types, enum references, statuses and surfaces. Unknown fields are rejected at every level (`unknown field "…"`), as the JSON Schema's `additionalProperties: false` does, so a registry that validates also passes the schema. `assertValidRegistry` throws a `TypeError` listing them. The JSON Schema is exported as `@typedintl/core/schema/errors-registry-1.json` (`$id` `https://unpkg.com/@typedintl/core/schema/errors-registry-1.json`, the file in the published package).

### `toRegistryJson(registry, { public? })`

The canonical projection: sorted keys, sorted sets (`surfaces`, enum values, domains by id, retired codes), defaults filled in, domains as objects, transport codes included, `extends` merged. Strings sort in code-unit order, never by the host's locale, so the projection and the contract hash computed from it are the same on every machine; reordering a set upstream does not change them. `public: true` strips `description`, domain `owner`, `extensions`, `visibility: "internal"` codes and the domains and enums only they use, deprecation and retirement `reason`s, and a `deprecated.replacedBy` that points at a stripped code. The public projection still validates. The CLI's `typedintl gen errors --lang json` writes it, and `--lang ts` wraps it in `defineErrors({...} as const)`.

### `createProblems(registry, options?)`

| Option           | Type                                                                   | Default                                 | Description                                                                                                                                                                                                      |
| ---------------- | ---------------------------------------------------------------------- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `typeBase`       | `string`                                                               | `registry.typeBase ?? "urn:typedintl:"` | Problem `type` prefix.                                                                                                                                                                                           |
| `requestId`      | `() => string \| undefined`                                            | none                                    | Current request id, sent as `requestId` and in `instance`. Every 5xx problem (`internal.unexpected` included) gets a generated `req_…` when none (or when it throws).                                             |
| `localize`       | `i18n` or `(code, params, locale) => { title?, detail? } \| undefined` | none                                    | Opt-in server localization of `title` / `detail`. An i18n object from `defineI18n({ errors: bindErrors(registry) })` renders `errors.<code>.title` / `.message` in the request locale (else its default locale). |
| `onInternal`     | `(error, requestId) => void`                                           | none                                    | Receives the cause of every `internal.unexpected` and, in development, a `TypeError` naming dropped undeclared params. A throwing `onInternal` is ignored.                                                       |
| `contractHeader` | `boolean`                                                              | `true`                                  | Send `Typedintl-Contract`.                                                                                                                                                                                       |
| `validateParams` | `boolean`                                                              | `true`                                  | Check params against their declared types in `toBody`; a mismatch (negative `bytes`, fractional `amountMinor`, `NaN`, `bigint`) becomes `internal.unexpected`.                                                   |

| Method                                 | Returns                                                                                                                                                                                                                                                     |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `problem(code, params?, options?)`     | `ProblemError` to throw. `params` is required iff the code has required params, and a code without params takes none; only declared params are sent. `options`: `detail`, `retryAfter` (a non-negative integer), `cause`, `fields` (`FieldProblemOf<R>[]`). |
| `field(path, code, params?)`           | An `errors[]` entry; `code` must have surface `"field"`.                                                                                                                                                                                                    |
| `validation(issuesOrFields, options?)` | `validation.failed` with `errors[]` from Standard Schema issues or field problems. Typed `never` (not callable) unless the registry has the server code `validation.failed`, that is, `extends: [validationCodes]`.                                          |
| `toBody(error, { locale? })`           | `{ status, headers, body }`. Never throws; unknown errors, internal-visibility codes and problems that cannot be encoded become `internal.unexpected`. `Content-Language` is sent only for a well-formed language tag.                                                                 |
| `toResponse(error, { locale? })`       | A Web `Response` with `application/problem+json`. Never throws.                                                                                                                                                                                             |
| `isProblem(error)`                     | `true` for a `ProblemError` with a code of this registry; narrows to `ProblemError<ServerProblemOf<R>>`.                                                                                                                                                    |

`problemHandler(problems, { locale? })` from `@typedintl/core/server/hono` is the Hono `onError` handler: `problems.toResponse(error)` with the locale from `c.var.locale`, and Hono `HTTPException` 400/404/413 mapped to the `request.*` preset codes. It carries `Vary` (merged), `Set-Cookie` (appended) and `Content-Language` (unless the problem set its own) over from `c.res`. Hono returns the `onError` response as is when one handler matched, so without this a localized error could be cached for every language.

For cross-origin clients, send `Access-Control-Expose-Headers: Typedintl-Contract`. Browsers hide that header from cross-origin scripts otherwise, and the client cannot report `contract-skew`.

### `createErrorClient(registry, options)`

```typescript
function createErrorClient(
  registry: ErrorRegistry | (() => PromiseLike<object>),
  options: CreateErrorClientOptions<R> & { intl: …; namespace?: … },
): ErrorClient<R>;
```

`registry` is a registry from `defineErrors`, or a loader that fetches it on first use: `createErrorClient(() => import("./api-errors"), { intl })`. The types come from the module. A loader keeps the registry (and its codes) out of the first load; see [Loading the registry on first use](#loading-the-registry-on-first-use).

| Option      | Type                                | Default                                   | Description                                                                                 |
| ----------- | ----------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------- |
| `intl`      | `{ t, getLocale, has? }`            | required                                  | A typed instance is checked for a complete `errors` section.                                |
| `adapters`  | `readonly ErrorWireAdapter[]`       | `[rfc9457Adapter, structuredCodeAdapter]` | Wire decoding.                                                                              |
| `namespace` | `ErrorNamespace \| readonly ErrorNamespace[]` | `"errors"`                      | Catalog section of the error messages: a name or a namespace value. A list is tried in order, per key. |
| `context`   | `ContextInputOf<R> \| (() => ContextInputOf<R>)` | required with context params | Values of the registry's context params; a function is read on every message.               |
| `timeZone`  | `string \| (() => string \| undefined)` | the viewer's                          | Time zone for `datetime` params; a function is read on every message. The built-in formatters write a zone the runtime does not know in the viewer's; `formatters` get it as given. |
| `formatters` | `ErrorParamFormatters`             | none                                      | Replace the built-in formatter of `datetime`, `date`, `duration_seconds`, `money`, `bytes`, `currency` or `list`. Each gets `(value, { locale, timeZone })` and returns a string, `undefined` for the built-in, or `null` to hide the value (a message that prints it falls back). Own properties only; a throw means the built-in. |
| `supportId` | `(problem) => string \| undefined`  | request id, else a generated `c_…` ref    | Id shown in `supportText`. A throwing callback falls back to the default.                   |
| `onIssue`   | `(issue: ErrorClientIssue) => void` | none                                      | `unknown-code`, `invalid-params`, `unknown-enum-value`, `contract-skew`, `missing-message`, `invalid-context`. A throwing callback is ignored. |

| Member                                                    | Description                                                                                                                                                                                                   |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `parse(input)`                                            | `Promise<Problem<R>>` from a `Response`, thrown fetch error, `ProblemError` or parsed body.                                                                                                                   |
| `from(input)`                                             | Synchronous `parse` for parsed bodies and errors. A `ProblemError` from `problems.problem()` (in-process, e.g. an SSR loader) decodes from the same document `toBody` would send.                             |
| `is(problem, code)`                                       | Narrows to the known problem with `code` (typed `params`).                                                                                                                                                    |
| `message(problem)`                                        | Localized, never empty (problems and field problems): the code's message, else its title, else the generic copy.                                                                                             |
| `present(problem)`                                        | `{ surface \| "silent", title?, message, action?, retryable, retryAfterSeconds?, supportText?, messageKey?, namespace?, contextUsed?, fields }`. See below.                                                   |
| `toFormErrors<Values>(problem, { fieldMap?, fields? })` | `FormErrorPayload`: an `ApiErrorPayload` for the form helpers plus `unmatched`; codes and JSON params stay untranslated. See below.                                                                          |
| `throwIfProblem(response)`                                | Returns an ok response, else throws `ProblemError` holding the decoded problem.                                                                                                                               |
| `t(key, params?)`                                         | Registry-aware translator for the form helpers (`formatFieldError(error, errors.t)`). For a code or `<namespace>.<code>.message`, `params` is typed as `ParamsOf<R, C>`. Other keys pass through to `intl.t`. |
| `t.dynamic(key, params?)`                                 | The same translator without compile-time checks, for keys only known at runtime.                                                                                                                              |
| `ready`                                                   | `true` once the registry is loaded; always for a registry given as a value.                                                                                                                                   |
| `preload()`                                               | `Promise<void>` that resolves when the registry is loaded (or failed to load); never rejects. Starts the load of a loader, once for every client of a binding.                                                |
| `subscribe(listener)`                                     | A store subscription: calls `listener` once when `ready` becomes `true` and returns an unsubscribe function. It never fires for a registry given as a value, and a listener added after the load is not called, so read `ready` first. |

#### Loading the registry on first use

With a loader, the module is fetched on the first use of the client (`parse()`, `present()` and the other methods) or on `preload()`, and shared by every client of a binding. Reading `client.registry`, or a binding, never starts the load.

- `parse()` and `throwIfProblem()` wait for the registry.
- The synchronous methods (`from`, `message`, `present`, `toFormErrors`, `t`) treat every code as unknown until it arrives: they return the generic copy, never throw, and start the load. Call `await client.preload()` first when the first message must be the real one.
- The loader must resolve to a registry made by `defineErrors` (a clone, JSON round trip or spread copy fails the load). The module's `default` export is used when it is a registry, else its one registry export; a module with several, or none, fails the load, naming its exports.
- A failed load is reported to `onIssue` as `registry-load-failed` and tried again by the next `parse()`, `throwIfProblem()` or `preload()`. Synchronous calls and renders do not retry.

A catalog written with `errorMessages(apiErrors)` imports the registry's value, which puts it back in the first load: use the type-only form of [`errorMessages`](#errormessagesregistry-syntax) there.

Only problems the client decoded are trusted. `message`, `present` and `toFormErrors` decode any other object first, including bodies shaped like decoded problems.

`present(problem)` fields:

- **`title`.** The code's `title`, else the generic title of its status (`generic.<status>.title`, then `generic.<class>.title`).
- **`message`.** Never the title again. When the code's message cannot be shown (missing, degraded or unshowable params), the generic copy stands in (`generic.<status>.message`, then `generic.<class>.message`). If that cannot render either, it is "Something went wrong." when a title shows, else the registry title, then "Something went wrong.".
- **`supportText`.** `errors.support` with `{id}` for 5xx, unknown and `internal.unexpected` problems, and when the code's own message is not shown.
- **`messageKey` and `namespace`.** The key `message` came from, without the namespace (`<code>.message`, `<code>.title` or `generic.<…>.message`), and its namespace. Absent for the registry title and the built-in fallback.
- **`contextUsed`.** The context params whose value changes `message`.

A message that prints a value it does not have falls back as above: an optional param that was not sent, a list count, a missing context param, a value a formatter returned `null` for.

`parse(response)` decodes a fetch `Response`:

- An empty or non-JSON body on an error status decodes like a body no adapter reads: `unknown` with the response's status for a 4xx, `internal.unexpected` for a 5xx. `response.invalid` is only for an unreadable body on a status that is not an error.
- Any 5xx that does not decode to a known registry code is `internal.unexpected`.
- `retryable` is the wire value, else the registry's default for the code. Without either (a code the registry does not know, or a 5xx that did not decode), it is `true` only for 408, 425, 429, 502, 503 and 504.
- The `Retry-After` header (seconds or an HTTP date) fills `retryAfterSeconds` when the body has no `retryAfter`.
- A `Typedintl-Contract` header that differs from the client's registry is reported as `contract-skew`.

`toFormErrors(problem, { fields })` matches `fields` as whole-segment prefixes: `items` takes `items.0.name`, and `items[0].name` is the same path. Field errors for other paths go to `unmatched` (in order, with their paths), and the first of them is also the form-level `form`, for a banner. Without `fields`, every field error is in `fields`. Pass the form's values type to check the names: `errors.toFormErrors<SignupValues>(problem, { fields: ["email"] })`.

`Problem<R>` is `KnownProblem<R> | DegradedProblem<R> | UnknownProblem<R>`, each with `status?`, `requestId?`, `supportId?`, `retryable`, `retryAfterSeconds?`, `detail?` (only for `safeDetails` codes below 500) and `fields`.

### `bindErrors(registry, options?)`

Returns an `ErrorBinding` for [`defineI18n({ errors })`](Core-Reference#definei18noptions): the registry (or a loader of it, as in `createErrorClient`; every client of the binding shares one load) plus the `createErrorClient` options other than `intl` (`context` included). `defineI18n` checks `messages.errors` (or the namespaces of `options.namespace` together) against the registry, and its result gets `errors` (a client bound to `intl`), `forLocale(locale).errors` and, from `@typedintl/core/providers/react`, [`useErrorClient()`](React-Reference#useerrorclient). The client code is only bundled by apps that call it.

### `errorMessages(registry, syntax?)`

```typescript
function errorMessages<
  R extends ErrorRegistry,
  S extends string = RegisteredSyntax,
  P extends boolean = false,
>(
  registry: R,
  syntax?: S | { readonly id: S },
  options?: { readonly part?: P },
): <const T extends ErrorCatalogBase>(
  messages: T &
    (P extends true ? CheckErrorMessagePart<R, T, S> : CheckErrorMessages<R, T, S>),
) => T;
```

A curried identity function that checks one locale's `errors` catalog section against the registry. Use it for every locale. It checks that:

- every code has a `message` (transport codes are optional)
- placeholders are declared, required (or context params) and used as their type allows; every `select` case of an enum or boolean param is one of its values or `other`, and no enum param is both printed and selected on
- `title` and `action` use no code params
- the label of every enum value a message prints, `generic.{client,server,network}.message` and `support` exist
- generic copy (`generic.<class or 4xx/5xx status>.{message,title}`) uses context params only
- no key is unknown to the registry (`ExcessErrorKeys`, numeric keys included); `fields.*` is free

`{ part: true }` checks one part of a catalog spread over several namespaces: what it holds is checked as usual, but it need not hold every code, label or generic message.

A second form checks the catalog from the registry's type alone, so the catalog never imports the registry's value (an app that loads its registry on first use keeps it out of the first load). Pass the syntax and `part` as type arguments:

```typescript
function errorMessages<R extends ErrorRegistry, S extends string, P extends boolean = false>(
  options?: { readonly part?: P },
): <const T extends ErrorCatalogBase>(messages: T & …) => T;
```

```ts nocheck
import { errorMessages } from "@typedintl/core/errors";
import type { apiErrors } from "./api-errors";

export const errors = errorMessages<typeof apiErrors, "icu">()({
  auth: { email_taken: { message: "{email} is already registered." } },
  // …
});
```

`errorMessages({ part: true })({ … })` without the registry type argument is a type error, since it would check nothing: write `errorMessages<typeof apiErrors, "icu", true>({ part: true })({ … })`, or pass the registry value.

A string `syntax` id must name a loaded syntax, so `"icu"` needs `import "@typedintl/core/syntax/icu"`; otherwise pass the adapter. `ErrorCatalogIssues<R, T, S>` is the union of problems without the excess-key check. `CatalogHasErrorMessages<I, R>` applies that check to an intl instance.

### `ProblemError`, `problemSerializer`

`ProblemError<P>` extends `Error` with `problem: P` (a server problem `{ code, params, fields, detail?, retryAfter? }`, or a decoded `Problem` on the client). `problemSerializer` is `{ key: "typedintl/problem", test, toJSON, fromJSON, toSerializable, fromSerializable }` for SSR transports such as TanStack Start's `createSerializationAdapter`.

- `toJSON` / `toSerializable` send a wire document. For a problem from `problems.problem()`, that is the sanitized document `toBody` sends. For a problem an error client decoded, it is the decoded fields with the `type` and `title` of its registry (an `unknown` problem without a code as `type: "about:blank"`), so a round trip keeps `known`, `degraded` and `unknown` problems as they were. For any other `ProblemError`, it is `internal.unexpected`.
- `fromJSON` / `fromSerializable` return a `ProblemError` that holds the document as untrusted data. `errorClient.from(error)` decodes it through the registry again.

### `mapIssueToCode(issue, isCode?)`

The Zod / Valibot issue to registry code table shared by `problems.validation()` and `createZodV4ErrorMap({ registry })` in `@typedintl/core/forms`.

| Issue                                                         | Code                                                                | Params                    |
| ------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------- |
| `invalid_type`, input missing                                 | `validation.required`                                               |                           |
| `invalid_type`                                                | `validation.type`                                                   | `expected`                |
| `too_small` / `too_big`, strings, arrays, sets                | `validation.min_length` / `max_length` (`validation.length` when exact) | `min` / `max`, `unit` |
| `too_small` / `too_big`, numbers                              | `validation.min` / `max`                                            | `min` / `max`             |
| `too_small` / `too_big`, numbers, exclusive (`gt`, `lt`)      | `validation.greater_than` / `less_than`                             | `min` / `max`             |
| `too_small` / `too_big`, dates                                | `validation.min_date` / `max_date`                                  | `min` / `max` (RFC 3339)  |
| `too_small` / `too_big`, a `bigint` bound no number holds exactly | `validation.format`                                             | `format: "range"`         |
| `invalid_format`                                              | `validation.format`                                                 | `format`                  |
| `invalid_value`                                               | `validation.one_of`                                                 | `values`                  |
| `custom` with `params.code` in the registry                   | that code                                                           | `params.params`           |

An exclusive date bound is moved by 1 ms onto `min_date` / `max_date`.

## Related

- [Error contract guide](Error-Contract): authoring, backend, frontend, forms, sharing, versioning
- [`@typedintl/core/forms`](Forms-Reference): the same codes for form validation
- [Message-key convention](Integrating-with-API-Errors#message-key-convention): the order of candidate keys
