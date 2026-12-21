Locale-bound formatters over a bounded cache of `Intl` objects. Framework independent; for its gzip size see the [README's size table](https://github.com/Kentakoong/typedintl/blob/main/README.md#subpath-exports). Guide: [Formatting dates, numbers and lists](Formatting).

```ts
import {
  compactWhenAbbreviated,
  createIntlFormatters,
  enDash,
  formatDateRange,
  formatDuration,
  formatNumberRange,
  getDisplayName,
  joinRange,
  joinSentences,
  rangeSeparator,
  selectPlural,
  sentenceSeparator,
  type IntlFormatters,
} from "@typedintl/core/intl";
```

| Export                                                                                                                                                          | Purpose                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [`createIntlFormatters`](#createintlformattersconfig)                                                                                                           | Create formatters bound to one locale.                                    |
| [`IntlFormatters`](#intlformatters), [`IntlFormattersConfig`](#createintlformattersconfig), [`PlainDateInput`](#plaindateinput)                                 | Types.                                                                    |
| [`getNumberFormat`](#cached-intl-constructors), `getDateTimeFormat`, `getRelativeTimeFormat`, `getListFormat`, `getDisplayNames`, `getCollator`, `getSegmenter` | Cached `Intl.*` instances.                                                |
| [`formatNumberRange`](#ranges), [`formatDateRange`](#ranges), [`joinRange`](#ranges), [`rangeSeparator`](#ranges)                                              | Ranges of numbers and dates as one phrase, and the locale's range mark.   |
| [`getDisplayName`](#getdisplaynamelocale-type-code)                                                                                                             | The name of one region, language, currency or script code.                |
| [`compactWhenAbbreviated`](#compactwhenabbreviatedlocale-amount)                                                                                                | Compact-notation options, only where the language abbreviates the amount. |
| [`enDash`](#ranges)                                                                                                                                             | A range `separator` that writes a hyphen as an en dash.                   |
| [`formatDuration`](#formatdurationlocale-value-options)                                                                                                         | A length of time (`2 hr, 5 min`).                                         |
| [`joinSentences`](#sentences), [`sentenceSeparator`](#sentences)                                                                                                | Sentences joined as the locale writes a paragraph.                        |
| [`selectPlural`](#selectplurallocale-value-type)                                                                                                                | The plural category of a number, from cached rules.                       |
| `RangeOptions`, `DurationOptions`, `DurationParts`, `DurationStyle`, `PlainDate`                                                                                | Types of the range and duration functions.                                |
| `createBoundedCache`, `BoundedCache`                                                                                                                            | The LRU cache type behind them. Internal plumbing, not covered by semver. |

The range, duration and sentence functions are standalone exports, not members of `createIntlFormatters`, so an app that never uses them does not ship them. They share the cache of `getNumberFormat` and its neighbours.

## `createIntlFormatters(config)`

```typescript
function createIntlFormatters(config: IntlFormattersConfig): IntlFormatters;
```

| Option            | Type                                     | Default                                         | Description                                                                                               |
| ----------------- | ---------------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `locale`          | `string`                                 | required                                        | BCP 47 locale all formatters are bound to, e.g. `"en-US"`.                                                |
| `timeZone`        | `string`                                 | system zone for `datetime`, UTC for `plainDate` | IANA time zone for `datetime` and for `Date`/epoch inputs of `plainDate`.                                 |
| `now`             | `Date \| number \| () => Date \| number` | `Date.now()`                                    | Clock for `datetime()` and the `Date` form of `relativeTime()`. A fixed value makes output deterministic. |
| `calendar`        | `string`                                 | `"gregory"`                                     | Calendar system for date formatting.                                                                      |
| `numberingSystem` | `string`                                 | `"latn"`                                        | Numbering system for numbers, dates and relative times. The default keeps Western digits in every locale. |
| `cacheSize`       | `number`                                 | `4096`                                          | Maximum cached `Intl` instances per formatter set; `0` disables caching.                                  |

```ts
import { createIntlFormatters } from "@typedintl/core/intl";

const fmt = createIntlFormatters({ locale: "en-US", timeZone: "UTC" });
fmt.plainDate("2025-01-31"); // "Jan 31, 2025"
fmt.money(1999, "USD"); // "$19.99"
```

## `IntlFormatters`

| Member                                    | Signature                                                                                                | Description                                                                                                                                                                                                                                                         |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `locale`                                  | `string`                                                                                                 | The bound locale.                                                                                                                                                                                                                                                   |
| `cache`                                   | `BoundedCache<object>`                                                                                   | The isolated cache holding this instance's `Intl` objects.                                                                                                                                                                                                          |
| `plainDate(date, options?)`               | `(date: PlainDateInput, options?: Omit<Intl.DateTimeFormatOptions, "timeZone">) => string`               | Format a calendar date. `YYYY-MM-DD` strings are never shifted across time zones; `Date`/epoch inputs are read in `timeZone` (UTC when unset). Default `dateStyle: "medium"`. Throws `RangeError` for a string that is not a real calendar date.                    |
| `datetime(date?, options?)`               | `(date?: Date \| number \| string, options?: Intl.DateTimeFormatOptions) => string`                      | Format a date and time. `date` defaults to `now`. Default `dateStyle: "medium"`, `timeStyle: "short"`. A format field in `options` (`month`, ...) replaces the default style; `timeZone`, `hour12`, `hourCycle`, `calendar` and `numberingSystem` only override it. |
| `number(value, options?)`                 | `(value: number, options?: Intl.NumberFormatOptions) => string`                                          | Format a number. Never prints `-0`; `signDisplay` defaults to `"negative"`.                                                                                                                                                                                         |
| `money(minorUnits, currency, options?)`   | `(minorUnits: number, currency: string, options?: Intl.NumberFormatOptions) => string`                   | Format an amount in minor units (`1999` is 19.99 USD) as currency. The divisor comes from the currency's fraction digits (JPY has none).                                                                                                                            |
| `relativeTime(value, unit, options?)`     | `(value: number, unit: Intl.RelativeTimeFormatUnit, options?: Intl.RelativeTimeFormatOptions) => string` | Format a signed amount and unit, e.g. `(-3, "day")` is "3 days ago".                                                                                                                                                                                                |
| `relativeTime(date, options?)`            | `(date: Date \| number, options?: Intl.RelativeTimeFormatOptions) => string`                             | Format the distance between `now` and `date`, rounding first and then choosing the largest fitting unit (month = 30 days, year = 365 days).                                                                                                                         |
| `formatList(items, options?)`             | `(items: Iterable<string>, options?: Intl.ListFormatOptions) => string`                                  | Join items with locale list punctuation: "a, b, and c".                                                                                                                                                                                                             |
| `displayName(code, options)`              | `(code: string, options: Intl.DisplayNamesOptions) => string \| undefined`                               | Localized name of a region, language, currency, ... (`type` is required). An unknown code returns the code itself (Intl's default `fallback: "code"`); pass `fallback: "none"` to get `undefined`.                                                                                                                                                                 |
| `createCollator(options?)`                | `(options?: Intl.CollatorOptions) => Intl.Collator`                                                      | A cached collator. Defaults to `{ numeric: true, sensitivity: "base" }`; your options override those defaults.                                                                                                                                                      |
| `graphemeLength(text)`                    | `(text: string) => number`                                                                               | Count user-perceived characters (emoji and combining marks count once).                                                                                                                                                                                             |
| `truncateGraphemes(text, max, ellipsis?)` | `(text: string, maxGraphemes: number, ellipsis?: string) => string`                                      | Truncate without splitting a grapheme cluster. The ellipsis (default `""`) counts toward `max` and is dropped when it would leave no room for content.                                                                                                              |

### `PlainDateInput`

```typescript
type PlainDateInput =
  | Date
  | number
  | `${number}-${number}-${number}`
  | (string & NonNullable<unknown>);
```

A `Date`, an epoch in milliseconds, or a `YYYY-MM-DD` string.

### Cached `Intl` constructors

```typescript
function getNumberFormat(
  locale: Intl.LocalesArgument,
  options?: Intl.NumberFormatOptions,
  cache?: BoundedCache<object>,
): Intl.NumberFormat;
```

`getDateTimeFormat`, `getRelativeTimeFormat`, `getListFormat`, `getDisplayNames` (options required), `getCollator` and `getSegmenter` have the same shape. Constructing an `Intl` object is expensive; these return a shared instance per locale and options from a bounded LRU cache (module-level by default, or the `cache` you pass). Treat the options object as immutable once passed: an unchanged object is recognized by identity. In development (`NODE_ENV` is not `"production"`), an options object mutated after its first use is detected: it gets a formatter built from its new contents and a one-time `console.warn`. Production builds skip that check, so a mutated object may return a formatter built from its old contents. `cache.clear()` drops every cached formatter.

Identity lookups remember only the last key for an options object. The LRU owns all cached formatter instances, so reading a key refreshes its position and eviction releases the cache's reference. Options that JSON cannot describe exactly are not cached: a custom prototype, a non-enumerable property, a `toJSON` method, or a value that is an object or function (Intl reads it through its `toString`). Each such call builds a new formatter, so pass plain object literals with enumerable, primitive values.

A locale tag Intl cannot read (`en_US`, a header's garbage) does not throw: the getters, `selectPlural` and the range and duration functions leave that tag out and keep the rest of a list (`["fr", "en_US"]` is French), with English standing in when no tag is left, so a page still renders. Outside production each such tag is warned about once. A bad option still throws.

```ts
import { getNumberFormat } from "@typedintl/core/intl";

getNumberFormat("de-DE", { style: "currency", currency: "EUR" }).format(19.99); // "19,99 €"
```

## Ranges

```typescript
function formatNumberRange(
  locale: string,
  start: number,
  end: number,
  options?: Intl.NumberFormatOptions & RangeOptions,
): string;
function formatDateRange(
  locale: string,
  start: PlainDate,
  end: PlainDate,
  options?: Omit<Intl.DateTimeFormatOptions, "timeZone"> & RangeOptions,
): string;
function formatDateRange(
  locale: string,
  start: Date | number,
  end: Date | number,
  options?: Intl.DateTimeFormatOptions & RangeOptions,
): string;
function joinRange(
  locale: string,
  start: string,
  end: string,
  options?: Intl.NumberFormatOptions & RangeOptions,
): string;
function rangeSeparator(
  format: Intl.NumberFormat | Intl.DateTimeFormat,
  separator?: RangeOptions["separator"],
): string;
```

- `formatNumberRange` writes a range of numbers as one phrase (`3–5`, `3–5 km`): the locale's mark, a shared unit or currency written once, and `~3` when both ends round to the same text. It throws a `RangeError` for `NaN` or `start` above `end`.
- `formatDateRange` collapses what both ends share: `YYYY-MM-DD` plain dates are never shifted by a time zone (default `dateStyle: "medium"`), and instants (`Date` or epoch ms) are read in `timeZone`, UTC by default. A time range pads its hours as the same options pad a single time (`hour: "2-digit"` gives `12:00 – 01:00 AM`), with the numbering system's own digit. With `timeZoneName`, each end carries its own zone name when the offset differs between them (`1:00 AM EST – 4:00 AM EDT`). Two instants on the same day that carry different zone labels (across a daylight-saving change) write the date once, as Intl writes a same-day range: `1 Nov 2026, 01:00 GMT-4 – 02:00 GMT-5` in `en-GB`. Both ends must be plain dates or both instants; it throws a `RangeError` otherwise, for a date that is not real, or for `start` after `end`.
- `joinRange` joins two ends formatted apart (each with its own label or style) with the mark the locale writes between the ends of a number range in that format (`20～80` in Japanese).
- `rangeSeparator(format, separator?)` returns the mark an `Intl.NumberFormat` or `Intl.DateTimeFormat` writes between a range's ends (`–`, Japanese `～`, Korean `~`), without a word every end opens or closes with.

`RangeOptions.separator` is written in place of the locale's mark and the spaces around it: `{ separator: "–" }` gives `3–5` where Spanish writes `3-5`, and `15%–20%` for `15% – 20%`. It may be a function of the locale's mark, to keep some: `enDash` turns a hyphen into an en dash and keeps any other mark, such as Japanese `～` (`joinRange("en", "3", "5", { separator: enDash })` is `3–5`). With a separator, the thin and no-break spaces Intl writes (which differ between ICU versions, so between server and browser) become plain spaces. Unset, the locale's own mark and spaces stay.

## `getDisplayName(locale, type, code)`

```typescript
function getDisplayName(
  locale: string | readonly string[],
  type: Intl.DisplayNamesType,
  code: string,
): string | undefined;
```

The name of one region, language, currency, script, calendar or date-time field code, from the cached `Intl.DisplayNames`, with English behind the locale (a list of locales is tried in order). A region code is upper-cased first. It answers `undefined`, never the code, when the runtime has no name for it or the code is not valid for the type, so the caller chooses what to show.

```ts
import { getDisplayName } from "@typedintl/core/intl";

getDisplayName("en", "region", "th"); // "Thailand"
getDisplayName(["fr-CA", "fr"], "currency", "THB"); // "baht thaïlandais"
getDisplayName("en", "region", "not a region"); // undefined
```

## `compactWhenAbbreviated(locale, amount)`

```typescript
function compactWhenAbbreviated(
  locale: string | readonly string[],
  amount: number,
): Intl.NumberFormatOptions;
```

Returns `{ maximumFractionDigits: 1, notation: "compact" }` only where the locale's compact form abbreviates `amount`, and `{}` otherwise, so an amount the language writes in full keeps its own digits. Spread it into the options of the formatter that writes the amount:

```ts
import { compactWhenAbbreviated, getNumberFormat } from "@typedintl/core/intl";

const money = { style: "currency", currency: "THB" } as const;
getNumberFormat("en", { ...money, ...compactWhenAbbreviated("en", 3123.45) }).format(3123.45); // "THB 3.1K"
getNumberFormat("en", { ...money, ...compactWhenAbbreviated("en", 312.45) }).format(312.45); // "THB 312.45"
```

## `formatDuration(locale, value, options?)`

```typescript
function formatDuration(
  locale: string,
  value: number | DurationParts,
  options?: DurationOptions,
): string;
```

Formats a length of time: `value` is seconds (rounded to whole ones, written as hours, minutes and seconds) or the parts (`{ hours: 2, minutes: 5 }`, whole numbers of one sign, from `years` to `milliseconds`). The runtime's `Intl.DurationFormat` and the per-unit fallback for runtimes without it write the same text. `options.style` is `"short"` (default), `"long"` or `"narrow"`, and each unit takes its own width as `Intl.DurationFormat` does: `{ style: "narrow", hours: "short", minutes: "short" }` gives `1 h 17 min` in Spanish. When every part is zero it writes zero of the smallest unit given (`0 min` for `{ minutes: 0 }`), else `0 sec`. It throws a `RangeError` for a part that is not a whole, finite number, or parts of mixed signs.

## Sentences

```typescript
function sentenceSeparator(locale: string): string;
function joinSentences(
  locale: string,
  sentences: readonly (string | null | undefined | false)[],
): string;
```

`joinSentences` joins the sentences that are there (`null`, `undefined`, `false` and `""` are skipped) with the locale's `sentenceSeparator`: one space, or none in Chinese and Japanese. Two sentences that always show together are one message, not a join. For rich text in JSX, put `sentenceSeparator(locale)` between the two parts as its own child.

## `selectPlural(locale, value, type?)`

The plural category of a number (`"zero"`, `"one"`, `"two"`, `"few"`, `"many"` or `"other"`), from a cached `Intl.PluralRules` with memoized results. `type` is `"cardinal"` (default) or `"ordinal"`. With the simple syntax, pick a variant with `t.match`: `t.match("items", selectPlural(intl.getLocale(), count), { count })`.

## Related

- [Formatting guide](Formatting): examples for every formatter
- [`@typedintl/core/errors`](Errors-Reference#param-formatters): `money`, `bytes`, `duration` and others as param formatters
