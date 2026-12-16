A syntax adapter decides how a message string is read: which placeholders it declares (typed at compile time) and how it is formatted at runtime. Pass one to `createIntl({ syntax })`. Guide: [Message syntax](Message-Syntax).

| Import                             | Adapter                                 | Messages look like                              |
| ---------------------------------- | --------------------------------------- | ----------------------------------------------- |
| `@typedintl/core`                        | `simpleSyntax` (default)                | `Hello {name}`, `Read <a>terms</a>`             |
| `@typedintl/core/syntax/icu`             | `icuSyntax`, `createICUSyntax(options)` | `{count, plural, one {# item} other {# items}}` |
| `@typedintl/core/syntax/icu/runtime`     | `createICURuntimeSyntax(options)`       | the same, precompiled by `typedintl compile`    |
| `@typedintl/core/syntax/icu/precompiled` | `icuSyntax`, `createICUSyntax(options)` | the same, precompiled by the build plugin       |
| `@typedintl/core/syntax/i18next`         | `i18nextSyntax`, `createI18nextSyntax(options)` | `{{name}}`, `item_one` / `item_other` keys      |

Gzip sizes per entry are in the [README's subpath table](https://github.com/Kentakoong/typedintl/blob/main/README.md#subpath-exports), measured on every build.

The syntax also types your parameters: with `icuSyntax`, `{count, plural, ...}` requires a `number`; with the simple syntax `{name}` accepts `string | number`.

## `simpleSyntax`

The default. `{name}` is replaced by a string or number param (spaces inside the braces are trimmed, so `{ name }` is `name`); each `<tag>...</tag>` is a required renderer param (self-closing `<br/>` receives an empty string). Tag names are letters, digits, `_` and `-`. Unknown placeholders stay verbatim. Tags are scanned in linear time even for unbalanced or deeply nested input. There is no plural logic: choose the variant in code with `t.match`, or use ICU.

## `@typedintl/core/syntax/icu`

ICU MessageFormat 1.0 backed by `@formatjs/icu-messageformat-parser` and the platform's `Intl`.

```ts
import {
  createICUSyntax,
  createIntl,
  defineI18n,
  icuSyntax,
  parseICU,
  ICUSyntaxError,
} from "@typedintl/core/syntax/icu";
```

`createIntl` and `defineI18n` from this entry are the core ones with `icuSyntax` as their default syntax, so the built-in simple syntax is not bundled. Their `syntax` option takes an adapter (another ICU instance from `createICUSyntax`), not a name, and a `config.syntax` other than `"icu"` is a type error. Add React with [`createReactI18n`](React-Reference#createreacti18ni18n).

### `icuSyntax` and `createICUSyntax(options?)`

`icuSyntax` is a shared `createICUSyntax()` instance. Create your own to add named styles or tune the cache; each instance owns its template and formatter caches.

| Option      | Type             | Default     | Description                                                                                                                                                                                                       |
| ----------- | ---------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `styles`    | `ICUNamedStyles` | none        | Named styles for `{n, number, name}`, `{d, date, name}` and `{t, time, name}`: `{ number?: Record<string, Intl.NumberFormatOptions>, date?: ..., time?: ... }`.                                                   |
| `timeZone`  | `string`         | host's zone | IANA time zone of every date and time in messages (`{d}` with a `Date`, `{d, date}`, `{t, time}`, named styles, `::` skeletons). A named style with its own `timeZone` keeps it; `createIntl({ timeZone })` wins. |
| `cacheSize` | `number`         | `4096`      | Maximum `Intl` formatter instances shared by the adapter; when full, that cache is cleared (each placeholder keeps the formatter it already built, so only placeholders that have not formatted yet build one again). Compiled templates are cached separately (up to 10,000, replaced at random when full; a template that fails to parse is cached too). |
| `memoSize`  | `number`         | `4096`      | Memoized plural categories and `#` number texts per locale, besides the counts 0-1023. `Infinity` never evicts; `0` turns the memo off.                                                                           |

```ts
import { createIntl } from "@typedintl/core";
import { createICUSyntax } from "@typedintl/core/syntax/icu";

const en = { total: "Total {amount, number, eur}" } as const;

const intl = createIntl({
  defaultLocale: "en",
  locales: { en },
  syntax: createICUSyntax({
    styles: { number: { eur: { style: "currency", currency: "EUR" } } },
  }),
});

intl.t("total", { amount: 5 }); // "Total €5.00"
```

Output matches `intl-messageformat` (formatjs) for the same template: `#` is the number only directly in a plural's (or selectordinal's) cases, so a `#` inside a `select` nested in a plural is literal text, and `'` starts quoted text before `'`, `{`, `}`, `<` and `>` (and before `#` inside a plural case). A `bigint` param is formatted exactly, with no rounding past 2^53, and a `bigint` plural count keeps `#` and `=n` exact.

Builtin styles are `integer`, `percent`, `decimal`, `scientific`, `compact` and number skeletons for `number`, and `short`, `medium`, `long`, `full` for `date` and `time`. `format()` throws `ICUSyntaxError` for malformed templates, a missing `other` case, unsupported argument types (`spellout`, `duration`, `ordinal`) and nesting deeper than 32; `createIntl` catches it, reports `reason: "format-error"` to `onMissing` and tries the next locale.

### `parseICU(source)`

```typescript
function parseICU(source: string): {
  ir: IRMessage;
  params: readonly string[];
  tags: readonly string[];
};
```

Parse a template to the intermediate representation the evaluator runs, plus the argument and tag names in first-use order. Throws `ICUSyntaxError` (`offset`, `line`, `column`, and a message ending with `(at line:column)`). Used by `typedintl compile` and by the runtime syntax's `parse` fallback.

## `@typedintl/core/syntax/icu/runtime`

```typescript
function createICURuntimeSyntax(
  options: ICURuntimeSyntaxOptions,
): SyntaxAdapter<"icu">;
```

Formats templates precompiled by `typedintl compile`, without bundling the ICU parser. It has the same id (`"icu"`) and parameter types as `icuSyntax`. Throws at creation when `compiled.version` does not match the runtime; re-run `typedintl compile`.

| Option                                        | Type                              | Default  | Description                                                                                                                                                                                                                                |
| --------------------------------------------- | --------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `compiled`                                    | `ICUCompiledMessages`             | required | The module generated by `typedintl compile`: `{ version, messages }`.                                                                                                                                                                      |
| `parse`                                       | `(template) => { ir: IRMessage }` | none     | Parser for templates missing from `compiled` (strings loaded at runtime). Pass `parseICU` to opt back into runtime parsing. Without it an unknown template throws `ICUNotCompiledError`, which `createIntl` reports as a `"format-error"`. |
| `styles`, `timeZone`, `cacheSize`, `memoSize` | as `createICUSyntax`              |          | Same as above.                                                                                                                                                                                                                             |

Also exported: `ICU_COMPILED_VERSION` and the type `ICUCompiledMessages` (from `@typedintl/core/syntax/icu`).

### `registerCompiled(messages, version)` and `hasCompiled(template)`

```typescript
function registerCompiled(
  messages: ICUCompiledMessages["messages"] | ICUPackedMessages,
  version: number,
): void;
function hasCompiled(template: string): boolean;
```

Plugin-facing but stable. `registerCompiled` merges messages into one registry shared by the whole JavaScript realm, keyed by template string. The registry lives on `globalThis` under `Symbol.for("typedintl.icu.compiled")`, so copies of the module in different chunks share it, and it holds no locale state, so concurrent SSR requests are safe. It accepts two shapes:

- verbose IR, `{ [template]: IRMessage }`, with `version` equal to `ICU_COMPILED_VERSION` (the shape `typedintl compile` writes);
- the packed array written by [`packCompiled`](#typedintlcoresyntaxicubuild), with `version` equal to `ICU_PACKED_VERSION`. Each packed message is decoded on its template's first lookup and cached, so loading a catalog only stores entries and never decodes messages that are not shown. A malformed packed message makes that lookup throw `[typedintl] Malformed precompiled ICU message: …`, which `t()` reports as a `"format-error"` before falling back; `t()` never throws.

Registering the same template again, in either shape, replaces the earlier entry. It throws a `[typedintl]` error when `version` does not match the runtime's version for that shape. The typedintl build plugins append a call to each catalog module, so lazy locale chunks carry their own IR. `hasCompiled` reports whether a template is registered (decoded or not), for tests and diagnostics. `createICURuntimeSyntax` does not read this registry.

## `@typedintl/core/syntax/icu/precompiled`

The module the typedintl build plugins (`@typedintl/cli/vite`, `@typedintl/cli/next`) substitute for `@typedintl/core/syntax/icu` in app code. It exports the same names and types, so user code still writes `syntax: icuSyntax` and type-checks identically with or without the plugin, but it bundles no ICU parser:

- `icuSyntax` and `createICUSyntax(options?)` format IR read from the `registerCompiled` registry, with the same `"icu"` id, options and output as the parser build. Templates without ICU syntax need no entry.
- A template missing from the registry throws `ICUNotCompiledError` (exported from `@typedintl/core/syntax/icu/runtime`), which `t()` reports as a `"format-error"` before falling back. `t()` never throws.
- `parseICU` throws `[typedintl] parseICU is unavailable: …`. Code that parses at runtime should import it from a module the plugin does not alias: exclude that module from the plugin with its `exclude` option.

You rarely import this module yourself. Remove the plugin and the same code runs on the full parser.

## `@typedintl/core/syntax/icu/build`

```typescript
function packCompiled(entries: Iterable<string | PackEntry>): PackedCompiled;

interface PackEntry {
  readonly template: string;
  readonly ref?: string; // an expression evaluating to `template`, e.g. `common.nav.home`
  readonly ir?: IRMessage; // `parseICU(template).ir`, when already parsed
}
interface PackedCompiled {
  readonly source: string; // a JavaScript array expression
  readonly version: number; // ICU_PACKED_VERSION
  readonly count: number;
}
```

Node and build-time only: it bundles the ICU parser, so never import it from app code. The typedintl build plugins call it to encode each catalog module's templates and append `registerCompiled(<source>, <version>)`. Templates are packed in iteration order, duplicates dropped; an invalid template throws `ICUSyntaxError`.

The packed format stores each message as a flat array of small numeric opcodes, omits defaults, and stores literal text as offsets into the template instead of repeating it, so each template appears once. With `ref`, the template is not repeated at all: the source holds the expression instead, which must be an identifier followed by `.name`, `[0]` or `["key"]` accessors (anything else throws `TypeError`) and must evaluate to exactly `template` where the source is pasted. Pass `ir` (from `parseICU(template).ir`) when you already parsed the template, so it is not parsed again. The build plugins emit a ref only when it provably reads the template (a top-level `const` of the catalog module and a path through plain object and array literals, never through a call such as `composeCatalogs`) and when it makes the gzipped module smaller: a literal within gzip's 32 KB window of an earlier copy costs only a back-reference, so in small catalogs the template is repeated and in large ones the ref is used. Every packed message is checked at build time to decode back to the parser's exact IR. Also exported: `ICU_PACKED_VERSION` and the type `ICUPackedMessages`.

```ts
import { packCompiled } from "@typedintl/core/syntax/icu/build";

packCompiled(["Hi {name}!"]);
// { source: '["Hi {name}!",[0,["name"],9]]', version: 2, count: 1 }
```

## `@typedintl/core/syntax/i18next`

```typescript
const i18nextSyntax: SyntaxAdapter<"i18next">;
function createI18nextSyntax(options?: I18nextSyntaxOptions): SyntaxAdapter<"i18next">;

interface I18nextSyntaxOptions {
  readonly cacheSize?: number; // default 256
}
```

`i18nextSyntax` is a ready adapter, passed as it is (`syntax: i18nextSyntax`), like `icuSyntax`. `createI18nextSyntax(options)` builds a new adapter with its own formatter cache, as `createICUSyntax(options)` does for ICU. `cacheSize` is the most `Intl` formatters (one per locale, time zone and placeholder format) it keeps; past it the cache is emptied and refilled on use, and `0` keeps none.

`{{var}}` interpolation and `_zero`, `_one`, `_two`, `_few`, `_many`, `_other` plural keys selected by a numeric `count` param with `Intl.PluralRules` (an exact `_zero` wins for `0`). `t("item", { count: 2 })` finds `item_other`; the base key `item` is a virtual key whose params are `count` plus the placeholders of every variant, and `has("item")` is `true`. Ordinal keys (`place_ordinal_one`, `place_ordinal_two`, ...) are selected with `t("place", { count, ordinal: true })`. A locale key that `Intl.PluralRules` rejects (such as `en_US`) is reported as a format error. `format` leaves unknown placeholders verbatim.

Formats use i18next's built-in names, through `Intl` in the message's locale:

| Placeholder                                                      | Output                                                                                           |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `{{n, number}}`, `{{n, number(minimumFractionDigits: 2)}}`       | `Intl.NumberFormat` with those options                                                           |
| `{{price, currency(EUR)}}`, `{{price, currency(currency: EUR)}}` | a currency amount                                                                                |
| `{{d, datetime}}`, `{{d, datetime(dateStyle: short)}}`           | `Intl.DateTimeFormat` in the instance's `timeZone`; `d` may be a `Date`, a timestamp or a string |

The param is named by the text before the comma (`{{price, currency(EUR)}}` needs `price`). An unknown format (`relativetime`, `list`, custom formatters), a `currency` without a code and a value of the wrong type leave the value unformatted. Not supported: context keys (`friend_male` with `context`), nesting (`$t(key)`), `formatParams`, the unescaped `{{- var}}` prefix and custom interpolation prefixes. `typedintl migrate --from i18next` converts those to ICU where it can.

```ts
import { createIntl } from "@typedintl/core";
import { i18nextSyntax } from "@typedintl/core/syntax/i18next";

const en = {
  item_one: "{{count}} item",
  item_other: "{{count}} items",
} as const;
const intl = createIntl({
  defaultLocale: "en",
  locales: { en },
  syntax: i18nextSyntax,
});

intl.t("item", { count: 1 }); // "1 item"
intl.t("item", { count: 2 }); // "2 items"
```

## Writing your own

Implement `SyntaxAdapter<Id>`: `{ id, format(template, params, locale, context?), resolveKey?(...), formatToParts?(template, params, locale, context?) }`, and augment `SyntaxParamMap` (and optionally `SyntaxKeyMap`) to type params for your `id`. `context` is a `FormatContext` (`{ timeZone? }`) with the instance's settings, absent when the instance sets none. See [Writing your own syntax](Message-Syntax#writing-your-own-syntax).
