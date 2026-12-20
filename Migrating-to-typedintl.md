typedintl keeps the shapes you already know (a `t` function, dotted keys, ICU messages, a provider and hooks), so migration is mostly mechanical. The biggest change is typing: catalogs are TypeScript or JavaScript modules, never JSON, and mistakes become compile errors.

Plan for any migration:

1. Convert catalogs. `typedintl migrate --from i18next`, `--from next-intl` or `--from json` turns your JSON files into namespace modules in one run: `export default defineMessages({ ... })` for the default locale and `export default { ... } satisfies TranslationOf<typeof ns>` for the others, in ICU syntax. It prints the `catalogs` pattern and the `"#locales/*"` import to set (see [Converting JSON catalogs](#converting-json-catalogs)).
2. Create the instance with `defineI18n({ config, load: namespaces() })` and the bound provider and hooks (see [Getting started](Getting-Started#namespace-modules) and [Lazy loading](Organizing-Translations#lazy-loading-locales-and-namespaces)).
3. Replace call sites: `useTranslations("Home")` becomes `useTranslations(home)` with `import home from "#locales/Home"`. Then run `tsc` and `typedintl check`: the compiler finds missing keys and parameter mismatches, and the checker finds unused keys, hardcoded text, parity problems and the keys left to fix.
4. Once `typedintl check` passes, delete the JSON files.

Examples of the old libraries below are shown as plain text because they depend on packages this repository does not install. Every typedintl snippet is type-checked.

## From next-intl

next-intl uses ICU messages, so keep your catalogs and use `icuSyntax`. The API names are close.

| next-intl                                                            | typedintl                                                                                                                                                 |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ICU messages in `messages/en.json`                                   | The same messages, `syntax: icuSyntax`. `typedintl migrate --from next-intl --in messages --out src/locales` writes one namespace module per top-level object (`src/locales/en/Home.ts`). |
| `i18n/request.ts` with `getRequestConfig`                            | `defineI18n({ config, syntax: icuSyntax, load: namespaces() })` and `createNextIntl(i18n, { ... })` in a shared `i18n.ts`.                                |
| `defineRouting({ locales, defaultLocale, localePrefix, pathnames })` | `prefixMode` and `pathnames` options of `createNextIntl`, or `defineLocalizedRoutes`. `localePrefix: "as-needed" \| "always" \| "never"` is `prefixMode`. |
| `createNavigation(routing)`                                          | `Link`, `usePathname`, `useRouter` and `getPathname` come from `createNextIntl`.                                                                          |
| `redirect`, `permanentRedirect` from navigation                      | Use Next's `redirect(getPathname({ href, locale }))`.                                                                                                     |
| `createMiddleware(routing)`                                          | `detectLocaleDetails` plus a few lines of middleware ([Next.js](Integrating-with-Next.js)). The `NEXT_LOCALE` cookie is `cookieName: "NEXT_LOCALE"`.        |
| `<NextIntlClientProvider locale messages>`                           | A `"use client"` wrapper around the bound `IntlProvider` ([Next.js](Integrating-with-Next.js)).                                                             |
| `useTranslations("ns")` (client)                                     | `useTranslations(ns)` with `import ns from "#locales/ns"`: scoped and typed by the namespace.                                                             |
| `await getTranslations("ns")` (server)                               | `await getTranslations(ns)`, which waits for the namespace's words.                                                                                        |
| `useLocale()` returns a string                                       | `useLocale()` returns `[locale, setLocale]`. `await getLocale()` on the server.                                                                           |
| `setRequestLocale(locale)`                                           | `setRequestLocale(locale)`. It throws outside a request scope; use `runWithLocale` in route handlers.                                                     |
| `t.rich("key", { b: (chunks) => <b>{chunks}</b> })`                  | `t("key", { b: (children) => <b>{children}</b> })`: tag renderers are ordinary params.                                                                    |
| `t.markup`                                                           | Renderers that return strings; the result is a plain string.                                                                                              |
| `t.raw("key")`                                                       | `t.list("key")` and `t.map("key")` for arrays and objects.                                                                                                |
| `t.has("key")`                                                       | `intl.has("key")` on your `createIntl` instance.                                                                                                          |
| `useFormatter()`: `number`, `dateTime`, `relativeTime`, `list`       | `createIntlFormatters({ locale })` from `@typedintl/core/intl`.                                                                                                 |
| `useNow()`, `useTimeZone()`                                          | `useNow()`; pass `timeZone` to `createIntlFormatters`.                                                                                                    |
| `onError`, `getMessageFallback`                                      | `onMissing` and `missing: "key" \| "empty" \| fn`.                                                                                                        |
| Types via `declare module "next-intl"` augmentation                  | None needed: types come from the namespace modules you import.                                                                                            |

Differences to know:

- A message no locale has renders its key (the full dotted key, including a `t.scope` prefix) in development and `""` in production, unless you set `missing`, and calls `onMissing`. Nothing throws.
- A message that fails to format (bad ICU) is reported as a `format-error` and the next locale in the fallback chain is tried.
- Unsupported ICU argument types (`spellout`, `duration`, `ordinal`) are compile errors.
- With namespace modules, a page loads only the words of the namespaces it renders, in its locale. The build plugin (`withTypedintl()`) does the splitting.
- Locale matching never crosses scripts (`zh-TW` is not matched to `zh-Hans`).

Before:

```text
// i18n/request.ts
export default getRequestConfig(async ({ requestLocale }) => {
  const locale = hasLocale(routing.locales, await requestLocale) ? await requestLocale : routing.defaultLocale;
  return { locale, messages: (await import(`../messages/${locale}.json`)).default };
});

// component
const t = useTranslations("Home");
return <p>{t.rich("terms", { link: (chunks) => <a href="/terms">{chunks}</a> })}</p>;
```

After (`src/locales/en/Home.ts` as `migrate` writes it, and `src/locales/fr/Home.ts` beside it):

```tsx group="next-intl"
// src/locales/en/Home.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({
  terms: "I accept the <link>terms</link>",
  items: "{count, plural, one {# item} other {# items}}",
});
// src/i18n.ts
import { defineI18n } from "@typedintl/core";
import { namespaces } from "@typedintl/core/namespace";
import { createNextIntl } from "@typedintl/core/providers/next";
import { icuSyntax } from "@typedintl/core/syntax/icu";

export const i18n = defineI18n({
  locales: ["en", "fr"],
  syntax: icuSyntax,
  load: namespaces(),
});
export const { useTranslations, getTranslations, Link } = createNextIntl(i18n);
// src/terms.tsx
"use client";

import home from "#locales/Home";
import { useTranslations } from "./i18n";

export function Terms() {
  const t = useTranslations(home);
  return (
    <p>{t("terms", { link: (children) => <a href="/terms">{children}</a> })}</p>
  );
}
// src/items.tsx
import home from "#locales/Home";
import { getTranslations } from "./i18n";

export async function Items({ count }: { count: number }) {
  const t = await getTranslations(home);
  return <p>{t("items", { count })}</p>;
}
```

## From i18next and react-i18next

Two options. **Convert to ICU** namespace modules with `typedintl migrate --from i18next` and use `icuSyntax` (plurals, ordinals and `_male`/`_female` context keys become ICU), or **keep the i18next message style** in catalog modules and use `i18nextSyntax`. JSON files are not catalogs either way: the messages move into `.ts` or `.js` modules.

| i18next / react-i18next                                                       | typedintl                                                                                                                                   |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `i18next.init({ lng, fallbackLng, resources })`                               | `createIntl({ defaultLocale, fallbackLocale, locales, syntax: i18nextSyntax })`                                                           |
| `{{name}}` interpolation                                                      | Same with `i18nextSyntax`; `{name}` after converting to ICU or with the simple syntax.                                                    |
| `t("item", { count })` with `item_one`, `item_other`                          | Same with `i18nextSyntax`: the base key `item` is typed with `count: number`. In ICU: `{count, plural, one {...} other {...}}`.           |
| `t("place", { count, ordinal: true })` with `place_ordinal_one`, …            | Same with `i18nextSyntax`. `migrate` converts the group to `{count, selectordinal, one {...} other {...}}`.                               |
| `useTranslation("ns")` returns `{ t, i18n }`                                  | `useTranslations("ns")` for `t`; `useLocale()` for the locale and its setter.                                                               |
| `ns:key` namespace separator                                                  | Not supported. Use `ns.key`, or `t.scope("ns")`.                                                                                            |
| Namespaces loaded by a backend (`i18next-http-backend`, `resourcesToBackend`) | Namespace modules with `load: namespaces()`: `useTranslations(ns)` suspends until they load, `await intl.loadNamespace(ns)` elsewhere.  |
| `i18n.changeLanguage("fr")`                                                   | `await intl.setLocale("fr")`; rejects for locales that are not configured.                                                                  |
| `i18n.language`, `i18n.languages`                                             | `intl.getLocale()`; the fallback chain is documented in [Getting started](Getting-Started#defaults-at-a-glance).                         |
| `i18n.on("languageChanged", cb)`                                              | `useOnLocaleChange(cb)` in React, `intl.subscribe(cb)` elsewhere.                                                                           |
| `i18n.exists("key")`                                                          | `intl.has("key")`.                                                                                                                          |
| `<Trans i18nKey="k" components={{ b: <b /> }} />`                             | Rich text (ICU or simple syntax, not `i18nextSyntax`): `t("k", { b: (children) => <b>{children}</b> })` with `<b>...</b>` in the message. |
| `t("k", { returnObjects: true })`                                             | `t.list("k")`, `t.map("k")`, `t.scope("k")`.                                                                                                |
| `t("k", { defaultValue })`                                                    | A catalog entry. A missing key renders the key in development and `""` in production; `missing` sets your own.                              |
| `missingKeyHandler`, `saveMissing`                                            | `onMissing(event)`.                                                                                                                         |
| Context suffixes (`friend_male`)                                              | Not supported by `i18nextSyntax`. ICU `select`: `migrate` turns `friend_male` / `friend_female` next to `friend` into `{context, select, male {...} female {...} other {...}}`. |
| `{{value, number}}` and other formatters                                      | `i18nextSyntax` formats `number`, `number(minimumFractionDigits: 2)`, `currency(EUR)` and `datetime(dateStyle: short)`. In ICU: `{value, number}`, `{when, date, short}`; `migrate` converts `number`, `date`, `time` and `datetime` and drops the others with a warning. |
| Nesting `$t(other.key)`                                                       | Not supported. Compose in code, or inline the text. `migrate` keeps it as literal text and warns.                                           |
| `keySeparator: false` (flat keys with dots)                                   | A key containing dots that exists as a flat property is found first, then the dotted path.                                                  |
| `i18next-parser` key extraction                                               | `typedintl check` (`undefined-key`, `unused-key`).                                                                                          |

Plural differences: i18next picks `_zero` only for `0` when present, then `Intl.PluralRules` categories, then `_other`. `i18nextSyntax` does the same. ICU `plural` also supports exact matches (`=0`, `=1`) and `#`.

Before:

```text
const { t, i18n } = useTranslation("cart");
t("item", { count });                     // item_one / item_other
<Trans i18nKey="terms" components={{ link: <a href="/terms" /> }} />
i18n.changeLanguage("fr");
```

After:

```tsx
import { createIntl } from "@typedintl/core";
import { createReactIntl } from "@typedintl/core/providers/react";
import { i18nextSyntax } from "@typedintl/core/syntax/i18next";

const en = {
  cart: {
    item_one: "{{count}} item",
    item_other: "{{count}} items",
  },
} as const;

const intl = createIntl({
  defaultLocale: "en",
  locales: { en },
  syntax: i18nextSyntax,
});
const { IntlProvider, useTranslations, useLocale } = createReactIntl(intl);

function Cart({ count }: { count: number }) {
  const t = useTranslations("cart");
  const [, setLocale] = useLocale();
  return (
    <>
      <p>{t("item", { count })}</p>
      <button onClick={() => void setLocale("en")}>English</button>
    </>
  );
}

export const App = () => (
  <IntlProvider>
    <Cart count={2} />
  </IntlProvider>
);
```

`i18nextSyntax` formats `{{name}}` placeholders (with the formats above) and plural and ordinal keys. It has no rich text: tags in an i18next message are returned as written, and the types do not offer tag renderers. For messages that used `<Trans>`, convert the catalog to ICU (or use the simple syntax) so tags become typed renderers. Preview first, then write the modules; `public/locales/en/cart.json` becomes `src/locales/en/cart.ts`:

```bash
typedintl migrate --from i18next --in public/locales --out src/locales --dry-run
typedintl migrate --from i18next --in public/locales --out src/locales
```

Every converted message is checked with the ICU parser, and anything lossy (a dropped format, a renamed `{{user.name}}` placeholder, `$t()` nesting) is listed as a warning. See [`typedintl migrate`](CLI-Reference#typedintl-migrate).

## From react-intl (FormatJS)

react-intl uses ICU messages: keep the strings, use `icuSyntax`.

| react-intl                                                                                               | typedintl                                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `<IntlProvider locale messages>`                                                                         | The `IntlProvider` from `createReactIntl(intl)`; `locale` prop is optional.                                                |
| `messages` (flat ids such as `app.title`)                                                                | Catalog modules. Flat dotted keys keep working; nested objects are also fine. `typedintl migrate --from json` converts the JSON files. |
| `defineMessages({ title: { id, defaultMessage } })`                                                      | Catalog entries: `defineMessages({ title: "..." })` from `@typedintl/core` in a namespace module, or an `as const` object. The catalog is the source of truth, not a `defaultMessage` next to the call. |
| `const intl = useIntl(); intl.formatMessage({ id }, values)`                                             | `const t = useTranslations(); t("id", values)`.                                                                            |
| `<FormattedMessage id values />`                                                                         | `<T id="id" params={values} />` (from `createReactIntl`).                                                                  |
| Rich text: `values={{ b: (chunks) => <b>{chunks}</b> }}`                                                 | `params`/values with `b: (children) => <b>{children}</b>`. Tag renderers receive a string, or a list when tags are nested. |
| `intl.formatNumber`, `formatDate`, `formatTime`, `formatRelativeTime`, `formatList`, `formatDisplayName` | `createIntlFormatters({ locale })`: `number`, `plainDate` / `datetime`, `relativeTime`, `formatList`, `displayName`.       |
| `<FormattedNumber>`, `<FormattedDate>`, ...                                                              | Call the formatters; there are no components.                                                                              |
| `intl.locale`                                                                                            | `useLocale()`.                                                                                                             |
| `onError`                                                                                                | `onMissing`.                                                                                                               |
| `@formatjs/cli extract`, `compile`                                                                       | Not needed. `typedintl check` validates usage against the catalogs.                                                        |
| `useIntl().messages` or dynamic ids                                                                      | Dynamic keys are not typed. Prefer `t.match` for a value-to-message map; the checker needs `dynamicPrefixes` for the rest. |

Before:

```text
const intl = useIntl();
intl.formatMessage({ id: "inbox", defaultMessage: "{count, plural, one {# message} other {# messages}}" }, { count });
intl.formatNumber(price, { style: "currency", currency: "EUR" });
```

After:

```tsx
import { useMemo } from "react";
import { createIntl } from "@typedintl/core";
import { createIntlFormatters } from "@typedintl/core/intl";
import { createReactIntl } from "@typedintl/core/providers/react";
import { icuSyntax } from "@typedintl/core/syntax/icu";

const en = {
  inbox: "{count, plural, one {# message} other {# messages}}",
} as const;
const intl = createIntl({
  defaultLocale: "en",
  locales: { en },
  syntax: icuSyntax,
});
const { IntlProvider, useTranslations, useLocale, T } = createReactIntl(intl);

function Inbox({ count, price }: { count: number; price: number }) {
  const t = useTranslations();
  const [locale] = useLocale();
  const format = useMemo(() => createIntlFormatters({ locale }), [locale]);
  return (
    <>
      <p>{t("inbox", { count })}</p>
      <T id="inbox" params={{ count }} />
      <p>{format.number(price, { style: "currency", currency: "EUR" })}</p>
    </>
  );
}

export const App = () => (
  <IntlProvider>
    <Inbox count={3} price={19.99} />
  </IntlProvider>
);
```

## Converting JSON catalogs

typedintl loads catalogs from TypeScript or JavaScript modules only. `typedintl check` reports each JSON catalog (a JSON file named for a locale where the `catalogs` globs look) as an `invalid-catalog` error that names the command to convert it, and the build plugins fail on one. Other JSON, such as `tsconfig.json` or fixtures, is not a catalog.

| Your project                                                              | Run                                                                                                                                           |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| typedintl with a `{locale}/{namespace}` (or `{namespace}/{locale}`) JSON pattern | `typedintl migrate --to namespaces`: writes the language files, points `catalogs` at them, adds the `"#locales/*"` import and converts the code |
| Any other JSON catalogs                                                   | `typedintl migrate --from json --in locales --out src/locales` (or `--from i18next` / `--from next-intl`), then set the printed `catalogs` pattern and `"#locales/*"` import |

`--from` writes one module per `{lng}/{ns}.json` file or namespace-first folder (`locales/pages/auth/en.json` becomes the namespace `pages.auth`), and one per top-level object of a whole-locale `{lng}.json`:

```bash
typedintl migrate --from json --in locales --out src/locales --dry-run
typedintl migrate --from json --in locales --in-place   # writes the .ts files next to the JSON
```

```ts group="convert"
// src/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({ title: "Checkout", total: "Total: {amount, number}" });
// src/locales/fr/checkout.ts
import type { TranslationOf } from "@typedintl/core";
import type checkout from "#locales/checkout";

export default {
  title: "Paiement",
  total: "Total : {amount, number}",
} satisfies TranslationOf<typeof checkout>;
```

A language file that exists is left as it is, with a warning, unless `--force`. `--to icu` writes ICU JSON instead of modules, for other tools. An app that loads whole catalogs (`defineI18n({ messages: en, load: { fr: () => import("./locales/fr.json") } })`) moves its code to namespaces too: `load: namespaces()` from `@typedintl/core/namespace` in place of `messages` and `load`, and `useTranslations(home)` with `import home from "#locales/Home"` in place of `useTranslations("Home")`. `typedintl check` lists the keys left to fix. Once it passes, delete the JSON files: `--in-place` leaves them beside the modules. See [`typedintl migrate`](CLI-Reference#typedintl-migrate) and [Organizing translations](Organizing-Translations#file-layouts).
