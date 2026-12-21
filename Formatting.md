typedintl formats values in two places. **Inside a message**, ICU arguments (`{amount, number}`, `{when, date}`, `{count, plural, ...}`) are formatted for the active locale and checked at compile time. **Outside a message**, `@typedintl/core/intl` gives you locale-bound formatters for the values that do not belong in a translation: table cells, chart labels, "3 days ago" next to a comment.

Both are thin layers over the platform's `Intl` objects, so the output depends on your runtime's CLDR data. The examples below show Node 22 output; another engine can differ in small details (spacing, abbreviations).

## Inside messages (ICU)

Use [`icuSyntax`](Message-Syntax#icu-messageformat) and put the formatting in the message. The translator then controls the format per locale.

```ts
import { createIntl, type LocaleShape } from "@typedintl/core";
import { createICUSyntax } from "@typedintl/core/syntax/icu";

const en = {
  cart: "{count, plural, =0 {Your cart is empty} one {# item} other {# items}}",
  total: "Total {amount, number, ::currency/USD}",
  progress: "{done, number, percent} complete",
  published: "Published {when, date, long}",
  followers: "{n, number, compact} followers",
  rank: "{place, selectordinal, one {#st} two {#nd} few {#rd} other {#th}}",
  price: "{amount, number, usd}",
} as const;

const de: LocaleShape<typeof en> = {
  cart: "{count, plural, =0 {Dein Warenkorb ist leer} one {# Artikel} other {# Artikel}}",
  total: "Summe {amount, number, ::currency/EUR}",
  progress: "{done, number, percent} abgeschlossen",
  published: "Veröffentlicht am {when, date, long}",
  followers: "{n, number, compact} Follower",
  rank: "{place}.",
  price: "{amount, number, usd}",
};

const intl = createIntl({
  defaultLocale: "en",
  locales: { en, de },
  syntax: createICUSyntax({
    // Named styles you can reference from any message: {amount, number, usd}.
    styles: { number: { usd: { style: "currency", currency: "USD" } } },
  }),
});

intl.t("cart", { count: 0 }); // "Your cart is empty"
intl.t("total", { amount: 19.99 }); // "Total $19.99"
intl.t("progress", { done: 0.4 }); // "40% complete"
intl.t("published", { when: new Date("2026-01-31T12:00:00Z") }); // "Published January 31, 2026"
intl.t("followers", { n: 12_345 }); // "12K followers"
intl.t("rank", { place: 22 }); // "22nd"
intl.t("price", { amount: 5 }); // "$5.00"

await intl.setLocale("de");
intl.t("total", { amount: 19.99 }); // "Summe 19,99 €"
```

What to know:

- **Argument types are checked.** `{amount, number}` requires a `number`, `{when, date}` a `Date` or a timestamp, `{count, plural, ...}` a `number`. Passing `"19.99"` is a type error.
- **Styles.** `number`: `integer`, `percent`, `decimal`, `scientific`, `compact`, or an ICU number skeleton such as `::currency/USD` or `::percent scale/100`. `date` and `time`: `short`, `medium`, `long`, `full`. Add your own with `styles.number`, `styles.date` and `styles.time`.
- **Time zones.** ICU `date` and `time` arguments (and `::` date skeletons) use the host's time zone unless you set one: `createIntl({ timeZone: "Europe/Berlin" })` or `defineI18n({ timeZone })` per instance, `createICUSyntax({ timeZone })` per adapter, or `<IntlProvider timeZone>` for a React subtree. The instance's zone wins over the adapter's, and a named style with its own `timeZone` keeps it. Set one on servers, where the host's zone is rarely the user's. For a per-call zone, format the value yourself with `@typedintl/core/intl` and pass the string in, as shown [below](#combining-both).
- **Currency amounts** in a message are major units (`19.99`). `money()` from `@typedintl/core/intl` takes minor units (`1999`), which is how most APIs and databases store prices.

## Plurals per locale

Every locale has its own plural categories, and each message must supply the ones its locale needs. Polish distinguishes `one`, `few`, `many` and `other`; English only `one` and `other`; Japanese only `other`.

```ts
import { createIntl } from "@typedintl/core";
import { icuSyntax } from "@typedintl/core/syntax/icu";

const en = { cart: "{count, plural, one {# item} other {# items}}" } as const;
const pl = {
  cart: "{count, plural, one {# produkt} few {# produkty} many {# produktów} other {# produktu}}",
};

const intl = createIntl({
  defaultLocale: "en",
  locales: { en, pl },
  syntax: icuSyntax,
});

await intl.setLocale("pl");
intl.t("cart", { count: 1 }); // "1 produkt"
intl.t("cart", { count: 2 }); // "2 produkty"
intl.t("cart", { count: 5 }); // "5 produktów"
intl.t("cart", { count: 22 }); // "22 produkty"
```

`typedintl check` reports a missing category per locale (rule `plural-completeness`), so a Polish translator who forgets `few` fails CI rather than showing "2 produktów" to users. The categories per language are listed in [Message syntax](Message-Syntax#plurals-per-locale). `=0 {...}` matches exactly zero in every language, which is the clean way to write "empty" states.

## Outside messages: `@typedintl/core/intl`

`createIntlFormatters` returns formatters bound to one locale. Each instance has its own bounded cache of `Intl` objects (`cacheSize`, default 4096), so creating them per request is cheap and never leaks memory.

```ts
import { createIntlFormatters } from "@typedintl/core/intl";

const fmt = createIntlFormatters({
  locale: "en-US",
  timeZone: "UTC",
  now: new Date("2026-06-01T12:00:00Z"),
});
```

Passing a fixed `now` makes relative times deterministic, which matters for tests and for server rendering (see [SSR](#server-rendering-and-hydration)). Without it the formatters read `Date.now()`.

### Numbers and currency

```ts
import { createIntlFormatters } from "@typedintl/core/intl";

const fmt = createIntlFormatters({ locale: "en-US" });
const de = createIntlFormatters({ locale: "de-DE" });

fmt.number(1_234_567.891); // "1,234,567.891"
de.number(1_234_567.891); // "1.234.567,891"
fmt.number(0.256, { style: "percent" }); // "26%"
fmt.number(1_234_567, { notation: "compact" }); // "1.2M"
fmt.number(12, { style: "unit", unit: "kilometer-per-hour" }); // "12 km/h"

// Amounts in minor units (cents). The currency decides the number of decimals.
fmt.money(1999, "USD"); // "$19.99"
fmt.money(1999, "JPY"); // "¥1,999"
de.money(1999, "EUR"); // "19,99 €"
fmt.money(1999, "EUR", { currencyDisplay: "name" }); // "19.99 euros"
```

`number()` never prints `-0`, and `money()` divides by the currency's own fraction digits (two for USD, none for JPY), so you never hard-code `/ 100`. The numbering system defaults to `"latn"` (Western digits) even for locales such as `ar-EG`; pass `numberingSystem: "arab"` to opt into native digits.

### Dates and times

`plainDate` is for calendar dates with no time (a birthday, a due date, a booking day). A `YYYY-MM-DD` string is **never shifted across time zones**, which is the classic off-by-one-day bug of `new Date("2026-01-31").toLocaleDateString()` in a western time zone. `datetime` is for instants and respects the configured time zone.

```ts
import { createIntlFormatters } from "@typedintl/core/intl";

const fmt = createIntlFormatters({ locale: "en-US", timeZone: "UTC" });

fmt.plainDate("2026-01-31"); // "Jan 31, 2026"
fmt.plainDate("2026-01-31", { dateStyle: "full" }); // "Saturday, January 31, 2026"
fmt.plainDate("2026-01-31", { month: "long", day: "numeric" }); // "January 31"

const instant = new Date("2026-06-01T15:30:00Z");
fmt.datetime(instant); // "Jun 1, 2026, 3:30 PM"
// A per-call time zone overrides the configured one.
fmt.datetime(instant, {
  dateStyle: "short",
  timeStyle: "short",
  timeZone: "Asia/Bangkok",
}); // "6/1/26, 10:30 PM"

fmt.plainDate("2026-02-31"); // throws RangeError: not a real calendar date
```

Options that name a field (`month`, `day`, ...) replace the default `dateStyle`; options such as `timeZone`, `hour12` and `hourCycle` only override it.

### Relative time

```ts
import { createIntlFormatters } from "@typedintl/core/intl";

const fmt = createIntlFormatters({
  locale: "en-US",
  now: new Date("2026-06-01T12:00:00Z"),
});

// From a date: the best unit is chosen after rounding.
fmt.relativeTime(new Date("2026-06-01T14:00:00Z")); // "in 2 hours"
fmt.relativeTime(new Date("2026-05-29T12:00:00Z")); // "3 days ago"

// From an explicit amount and unit.
fmt.relativeTime(-3, "day"); // "3 days ago"
fmt.relativeTime(-1, "day", { numeric: "auto" }); // "yesterday"
```

### Lists, names and sorting

```ts
import { createIntlFormatters } from "@typedintl/core/intl";

const fmt = createIntlFormatters({ locale: "en-US" });
const de = createIntlFormatters({ locale: "de-DE" });

fmt.formatList(["a", "b", "c"]); // "a, b, and c"
fmt.formatList(["a", "b", "c"], { type: "disjunction" }); // "a, b, or c"
de.formatList(["a", "b", "c"]); // "a, b und c"

fmt.displayName("TH", { type: "region" }); // "Thailand"
fmt.displayName("fr", { type: "language" }); // "French"
fmt.displayName("THB", { type: "currency" }); // "Thai Baht"

// Natural sort order for the locale; numbers compare as numbers by default.
["item10", "item2"].sort(fmt.createCollator().compare); // ["item2", "item10"]

fmt.graphemeLength("Hi 👩‍👩‍👧"); // 4, not 8
fmt.truncateGraphemes("Hello 👩‍👩‍👧 world", 9, "…"); // never splits the emoji
```

Without an instance, `getDisplayName(locale, type, code)` from `@typedintl/core/intl` names one region, language, currency or script code, with English behind the locale, and answers `undefined` (never the code) when the runtime has no name. `compactWhenAbbreviated(locale, amount)` gives compact-notation options only where the language abbreviates that amount (`THB 3.1K` in English, `THB 312.45` for a smaller one): spread it into the options of the formatter that writes the amount. See the [reference](Formatters-Reference#getdisplaynamelocale-type-code).

### Ranges, durations and sentences

These are standalone functions of `@typedintl/core/intl`, not members of `createIntlFormatters`, so an app that never writes a range ships none of them. Each takes the locale first.

```ts
import {
  enDash,
  formatDateRange,
  formatDuration,
  formatNumberRange,
  joinRange,
  joinSentences,
} from "@typedintl/core/intl";

formatNumberRange("en", 3, 5); // "3–5"
formatNumberRange("es", 3, 5); // "3-5"
formatNumberRange("es", 3, 5, { separator: "–" }); // "3–5": one mark for every locale
formatNumberRange("en", 3, 5, { style: "unit", unit: "kilometer" }); // "3–5 km"
formatDateRange("en", "2026-01-10", "2026-01-15"); // "Jan 10 – 15, 2026" (plain dates, never shifted)

formatDuration("en", { hours: 2, minutes: 5 }); // "2 hr, 5 min"
formatDuration("en", 4620, { style: "narrow" }); // "1h 17m" (seconds)
formatDuration("es", 4620, { style: "narrow", hours: "short", minutes: "short" }); // "1 h 17 min"

joinRange("ja", "20", "80"); // "20～80": two ends formatted apart, the locale's range mark between
joinRange("en", "3", "5", { separator: enDash }); // "3–5": a hyphen mark becomes an en dash, other marks stay
joinSentences("en", ["Saved.", null, "Undo it from the menu."]); // "Saved. Undo it from the menu."
joinSentences("ja", ["保存しました。", null, "メニューから元に戻せます。"]); // no space in Japanese
```

`separator` replaces the locale's range mark and the spaces around it, and makes the output the same on every ICU version (Intl writes thin and no-break spaces that differ between versions, so between a server and a browser). A function keeps some marks: `enDash` turns a hyphen into an en dash and keeps Japanese `～`. Two instants on the same day that carry different zone labels (across a daylight-saving change) write the date once. `rangeSeparator(format)` gives the mark itself. A locale tag Intl cannot read (`en_US`) never throws here or in the getters: it is left out, English stands in when nothing is left, and development warns once. See the [reference](Formatters-Reference#ranges).

## Rich text

Tags in a message become typed renderers, so a link or a bold run stays inside the translation instead of being glued together from fragments. ICU and the default syntax both support them:

```ts
import { createIntl } from "@typedintl/core";

const en = {
  terms: "I accept the <link>terms</link> and <b>privacy policy</b>.",
} as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

intl.t("terms", {
  link: (children) => `<a href="/terms">${children}</a>`,
  b: (children) => `<strong>${children}</strong>`,
});
// "I accept the <a href="/terms">terms</a> and <strong>privacy policy</strong>."
```

Return strings and you get a string; return objects and you get a list of parts (see [Rich text](Message-Syntax#rich-text)). In React, `t()` returns a `ReactNode`, so renderers can return JSX directly (see [React](Integrating-with-React)). When the result becomes an HTML string (an email, a PDF), give that instance `syntax: escapingSyntax(icuSyntax)` from `@typedintl/core`: every string argument is then escaped for HTML before it formats ([`escapingSyntax`](Core-Reference#escapingsyntaxsyntax)).

## Combining both

When a message needs a value that only `Intl` options can produce (a specific time zone, a relative time), format it first and pass the string as a parameter:

```ts
import { createIntl } from "@typedintl/core";
import { createIntlFormatters } from "@typedintl/core/intl";

const en = { updated: "Updated {when}" } as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

const fmt = createIntlFormatters({
  locale: intl.getLocale(),
  timeZone: "Asia/Bangkok",
});
intl.t("updated", {
  when: fmt.datetime(new Date("2026-06-01T15:30:00Z")),
}); // "Updated Jun 1, 2026, 10:30 PM"
```

In React, create the formatters once per locale:

```tsx
import { useMemo } from "react";
import { createIntlFormatters } from "@typedintl/core/intl";
import { useLocale, useNow } from "@typedintl/core/providers/react";

export function RelativeTime({ date }: { date: Date }) {
  const [locale] = useLocale();
  const now = useNow({ updateInterval: 60_000 });
  const fmt = useMemo(
    () => createIntlFormatters({ locale, now }),
    [locale, now],
  );
  return <time dateTime={date.toISOString()}>{fmt.relativeTime(date)}</time>;
}
```

## Server rendering and hydration

A relative time such as "in 2 hours" differs between the server render and the browser's first render unless both use the same clock. Pass one fixed `now` to both: on the server `<IntlProvider now={Date.now()}>`, and read it with `useNow()` (without `updateInterval`) in components. The same applies to a time zone: pass an explicit `timeZone` (to `createIntl` or `defineI18n` for messages, to `createIntlFormatters` for formatters) instead of relying on the system zone when the server and the user might disagree. See [SSR and hydration](Integrating-with-Next.js#ssr-and-hydration).

## Related

- [Message syntax](Message-Syntax): ICU, i18next and simple syntax, plurals, rich text
- [`@typedintl/core/intl` reference](Formatters-Reference): every formatter and option
- [Error messages](Integrating-with-API-Errors#formatting-params): `money`, `bytes`, `duration` and friends as param formatters for translated API errors
