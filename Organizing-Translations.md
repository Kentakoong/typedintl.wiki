This guide answers the questions every project asks once it has more than one screen: where do translation files live, how deep may keys nest, how do I split a big catalog, when do I load locales lazily, and how do translators fit in. The rules below are what typedintl's types and `typedintl check` both understand, so following them keeps `tsc` and the CLI in agreement.

Contents: [file layouts](#file-layouts), [why modules](#why-catalogs-are-modules), [nesting depth](#nesting-and-key-depth), [key naming](#key-naming), [plurals and selects](#plurals-and-selects), [shared and feature namespaces](#shared-and-feature-namespaces), [composeCatalogs](#composing-catalogs), [locale parity](#keeping-locales-in-parity), [lazy loading](#lazy-loading-locales-and-namespaces), [dynamic keys](#dynamic-keys), [translators and TMS](#working-with-translators), [ICU precompilation](#precompiling-icu-for-production), [build-verified catalogs](#build-verified-catalogs).

## File layouts

Catalogs are TypeScript or JavaScript modules (`.ts`, `.mts`, `.js`, `.mjs`). The CLI and the build plugins read nothing else: `typedintl check` reports a JSON file where the `catalogs` globs look as an `invalid-catalog` error, and `typedintl migrate` converts it (see [Migrating](Migrating-to-typedintl)). Pick one of three layouts.

### One folder per locale, one module per namespace

The layout for most apps, and the one that loads lazily without a loader of your own. A namespace is a slice of the catalog owned by one feature or screen, and each one is a module per locale:

```text
src/locales/
  en/
    common.ts
    checkout.ts
  fr/
    common.ts
    checkout.ts
```

**`package.json`** maps the namespace names to the main language's files, and **`typedintl.config.ts`** names the pattern:

```json
{ "imports": { "#locales/*": "./src/locales/en/*.ts" } }
```

```ts group="ns"
// typedintl.config.ts
import { defineConfig } from "@typedintl/core/config";

export default defineConfig({
  locales: ["en", "fr"], // the first is the main language
  catalogs: "src/locales/{locale}/{namespace}.ts",
});
```

The main language's file wraps its words in `defineMessages`. Every other language's file exports plain words, checked against it with `satisfies TranslationOf<typeof ns>`:

```ts group="ns"
// src/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({
  title: "Checkout",
  total: "Total: {amount}",
  payment: { title: "Pay by card" },
});
```

```ts group="ns"
// src/locales/fr/checkout.ts
import type { TranslationOf } from "@typedintl/core";
import type checkout from "#locales/checkout";

export default {
  title: "Paiement",
  total: "Total : {amount}",
  payment: { title: "Payer par carte" },
} satisfies TranslationOf<typeof checkout>;
```

Code imports a namespace by its name, never by a language's path: `import checkout from "#locales/checkout"`. The import is a handle typed from the main language's words, and `useTranslations(checkout)` (or `t.scope(checkout)`) reads it with keys relative to the namespace. The CLI names the keys below the namespace (`checkout.payment.title`) in its reports and in `export`. A `{locale}/{namespace}` pattern gives one namespace per file name; for nested namespaces, put the namespace first: `src/locales/{namespace}/{locale}.ts` makes `src/locales/settings/profile/en.ts` the namespace `settings.profile`, imported as `#locales/settings/profile` (and the `imports` entry is `"./src/locales/*/en.ts"`). The `language-file-form` rule of `typedintl check` keeps each file in its role's form, and `locale-imports-entry` checks the `imports` entry.

### One file per locale

Best for small apps (up to a few hundred messages) and for catalogs written in code with `createIntl` or `defineI18n({ messages, load })`:

```text
locales/
  en.ts
  fr.ts
  th.ts
```

```ts group="guide"
// locales/en.ts
// The default locale is the type source. `export default` makes the module usable with `load`.
const en = {
  common: { save: "Save", cancel: "Cancel" },
  checkout: { title: "Checkout", total: "Total: {amount}" },
} as const;

export default en;
```

```ts group="guide"
// locales/fr.ts
import type { LocaleShape } from "@typedintl/core";
import type en from "./en";

const fr: LocaleShape<typeof en> = {
  common: { save: "Enregistrer", cancel: "Annuler" },
  checkout: { title: "Paiement", total: "Total : {amount}" },
};

export default fr;
```

The CLI's default `catalogs` pattern (`locales/**/*.{ts,mts,js,mjs}`) already matches this, and the locale is the file name. The top-level keys (`common`, `checkout`) play the part of namespaces: `useTranslations("checkout")` scopes to one.

### Colocated feature catalogs

Keep a feature's words next to its code, one folder per feature. This is the namespace-first pattern with the feature folder as the namespace:

```text
src/features/
  cart/
    cart.tsx
    locales/
      en.ts
      fr.ts
  auth/
    auth.tsx
    locales/
      en.ts
      fr.ts
```

**`typedintl.config.json`**

```json
{
  "defaultLocale": "en",
  "locales": ["en", "fr"],
  "catalogs": "src/features/{namespace}/locales/{locale}.ts",
  "include": ["src/**/*.{ts,tsx}"]
}
```

with `"imports": { "#locales/*": "./src/features/*/locales/en.ts" }` in `package.json`. `src/features/cart/locales/en.ts` is the namespace `cart` (`#locales/cart`), and its files hold the bare words, in the same forms as above. Keep the catalogs in their own `locales` folder: a pattern such as `src/features/{namespace}/{locale}.ts` also lists the feature's other `.ts` files as catalog candidates, and `typedintl check` then skips them as source.

### Which layout?

| Situation                                                       | Layout                                  |
| --------------------------------------------------------------- | --------------------------------------- |
| Under about 300 messages, one team, catalogs passed in code     | One file per locale                     |
| Several teams, lazy loading, or a TMS with per-namespace units  | Folder per locale, module per namespace |
| Feature teams own their code and copy                           | Colocated feature catalogs              |

You can start with one file per locale and split it later: move each top-level key into its own module per locale (the `checkout` object of `locales/en.ts` becomes `src/locales/en/checkout.ts`, without the wrapping key), set the `catalogs` pattern, and run `typedintl migrate --to namespaces`. It rewrites the language files into their forms, the `useTranslations("checkout")` calls into imports and the instance into `load: namespaces()`. See [Migrating](Migrating-to-typedintl).

## Why catalogs are modules

A catalog module is code the compiler reads, so it carries what a data file cannot:

- **Types.** `tsc` reads each message's text: keys and exact parameters come from the main language (`"Total: {amount}"` requires `{ amount }`), and `satisfies TranslationOf<typeof ns>` checks every other language as you type (the same keys, each placeholder and each tag). A JSON import would widen every message to `string`.
- **Comments and constants.** A comment next to a message tells translators where it shows, and a top-level `const` (a brand name, a shared phrase) keeps one value in several messages. `export` sends the text, and `import` keeps the comments and constants.
- **No second source.** The files that type `t()` are the files the bundler splits and the CLI checks. Translators and TMS tools still get PO, XLIFF or JSON files: `typedintl export` writes them from the modules and `typedintl import` merges the translations back, key by key (see [Working with translators](#working-with-translators)).

The CLI reads a catalog module statically, from **one file**, without running it: the `default` export (the argument of `defineMessages(...)`), or else the first exported `const`. It follows constants, spreads and `composeCatalogs(...)` or `variableList(...)` calls within that file, but it does not follow imports. Point `catalogs` at the files that hold the words, not at a barrel that re-exports them.

## Nesting and key depth

Keys are dotted paths to string messages (`checkout.cart.title`). The type-level limit is **8 segments**: a message may sit at most 8 levels deep. An object at the eighth segment (so a message at the ninth) is where typing stops, and instead of silently losing keys the key union gets a branded marker:

```ts
import { createIntl } from "@typedintl/core";

const en = {
  ok: { a: { b: { c: { d: { e: { f: { g: "eight segments: typed" } } } } } } },
  tooDeep: {
    a: {
      b: { c: { d: { e: { f: { g: { h: "nine segments: not typed" } } } } } },
    },
  },
} as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

intl.t("ok.a.b.c.d.e.f.g");
// @ts-expect-error nesting deeper than 8 levels is not typed
intl.t("tooDeep.a.b.c.d.e.f.g.h");
```

The error text names the limit: `... parameter of type '"tooDeep.a.b.c.d.e.f.g.[typedintl] nesting deeper than 8 levels is not typed"'`. The runtime has no limit; only the types stop. `typedintl check` has no depth limit either. For catalogs keyed by deep folder paths, raise the type-level limit with `maxDepth` in [`Register`](Core-Reference#types) (`interface Register { maxDepth: 12 }`); set it no higher than the deepest key needs, since a deeper limit costs type-checking time.

**Recommended depth is two to four segments**: `feature.section.message`. Deeper nesting makes keys long, makes selectors slow to autocomplete and increases type-checking cost. If you find yourself at five levels, you probably want a new namespace (`checkout.cart.item.title` becomes the `cart` namespace with `item.title`) and a scoped `t`:

```ts
import { createIntl } from "@typedintl/core";

const en = { checkout: { cart: { item: { title: "Item" } } } } as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

// keys are relative, and only these keys type-check
const tCart = intl.t.scope("checkout.cart");
tCart("item.title");
```

Scoping also keeps large catalogs cheap to type-check, see [Troubleshooting](Troubleshooting#type-checking-is-slow).

## Key naming

- Name keys by **purpose and place**, not by the English text. `checkout.pay` survives a copy change; `checkout.payNow` becomes wrong when the button says "Continue".
- Use one casing convention. `camelCase` or `snake_case` both work and neither needs quoting in `$.checkout.payNow` selectors. Avoid `-` in keys: selectors then need `$["pay-now"]`.
- Do not put dots inside a key name. The dot is the path separator.
- Do not name keys `__proto__`, `constructor` or `prototype`, at any depth. The build plugins refuse them (see [build-verified catalogs](#build-verified-catalogs)), and catalogs loaded at runtime and `composeCatalogs` drop them.
- Numeric keys are allowed and useful for HTTP-like lookups: `status: { 200: "OK", 404: "Not found" }` with `t.match("status", 404)`.
- Reserved by convention: the helpers in [API errors](Integrating-with-API-Errors) read `errors.*` and `fields.*`, and the form helpers in [Forms](Integrating-with-Forms) read `validation.*`. Keep those names for those purposes.

## Plurals and selects

Put the plural **inside one message** instead of splitting it across keys. With ICU syntax the translator sees the whole sentence and each locale supplies the categories it needs:

```ts
import { createIntl, type LocaleShape } from "@typedintl/core";
import { icuSyntax } from "@typedintl/core/syntax/icu";

const en = {
  cart: {
    items:
      "{count, plural, =0 {Your cart is empty} one {# item} other {# items}}",
  },
  profile: {
    greeting: "{gender, select, female {She} male {He} other {They}} joined",
  },
} as const;

const pl: LocaleShape<typeof en> = {
  cart: {
    items:
      "{count, plural, =0 {Twój koszyk jest pusty} one {# przedmiot} few {# przedmioty} many {# przedmiotów} other {# przedmiotu}}",
  },
  profile: {
    greeting:
      "{gender, select, female {Dołączyła} male {Dołączył} other {Dołączyło}}",
  },
};

const intl = createIntl({
  defaultLocale: "en",
  locales: { en, pl },
  syntax: icuSyntax,
});
intl.t("cart.items", { count: 3 });
```

Which categories a locale needs depends on the language (`one` and `other` for English, `one`, `few`, `many` and `other` for Polish, only `other` for Japanese or Thai). The `plural-completeness` rule of `typedintl check` reports a missing category per locale. See [Message syntax](Message-Syntax#plurals-per-locale).

Place a plural or select message in the namespace of the feature that uses it. Do not move it to `common` just because two screens show a count: counts are rarely worded identically.

With the **simple** syntax there are no in-message plurals. Store the variants as sibling keys and pick one in code with `t.match`; with **i18next** syntax, `item_one` and `item_other` are siblings selected by `count`. See [Message syntax](Message-Syntax).

## Shared and feature namespaces

Use two kinds of namespace:

| Namespace              | Holds                                                                      | Rule of thumb                                                                          |
| ---------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `common`               | Generic words: Save, Cancel, Close, Back, Loading, Yes, No                 | Only text that is **identical in meaning** everywhere.                                 |
| One per feature        | `checkout`, `settings`, `auth`: titles, labels, descriptions, empty states | The feature owns its copy. Do not read another feature's keys.                         |
| `errors`, `validation` | API error messages and form validation messages                            | See [API errors](Integrating-with-API-Errors) and [Forms](Integrating-with-Forms). |
| `fields`               | Field labels used in error messages                                        | Read by the error resolver.                                                            |
| `meta` (optional)      | Page titles and descriptions for SEO                                       | Keeps head tags separate from UI copy.                                                 |

Sharing a message between features couples their wording. If two screens say "Save", share `common.save`. If two screens say "Save changes to your profile" and "Save changes to your team", they are different messages that happen to look alike; give each its own key. The `duplicate-value` rule of `typedintl check` points out candidates, and you decide.

In components, scope with the namespace so keys stay short: `useTranslations(checkout)` (React) or `await getTranslations(checkout)` (Next.js), with `import checkout from "#locales/checkout"`. With one catalog in code, the namespace is a key: `useTranslations("checkout")`.

## Composing catalogs

`composeCatalogs` deep-merges fragments left to right, replaces arrays rather than concatenating them, and keeps a precise merged type. Use it to assemble per-feature TypeScript fragments:

```ts group="guide"
// src/i18n/en.ts
import { composeCatalogs } from "@typedintl/core";

const common = { common: { save: "Save", cancel: "Cancel" } } as const;
const cart = { cart: { title: "Cart", total: "Total: {amount}" } } as const;
const auth = { auth: { title: "Sign in" } } as const;

export const en = composeCatalogs(common, cart, auth);
```

```ts group="guide"
// src/i18n/compose.ts
import { createIntl } from "@typedintl/core";
import { en } from "./en";

export const intl = createIntl({ defaultLocale: "en", locales: { en } });

intl.t("cart.total", { amount: "$5" });
intl.t("common.save");
```

This is for catalogs written in code; with namespace modules each feature's words are already their own module, and nothing needs composing. Keep the top-level keys disjoint, because a later fragment replaces an earlier one at the same key. The CLI reads `composeCatalogs(a, b)` when `a` and `b` are variables of the same file.

### Sharing a catalog between packages

A shared package can ship its own catalog and let each app mount it at the same paths. The app's instance (over the wider catalog) is assignable to the shared code's type (over the narrower one), also through a generic receiver, so the shared code needs no cast. The reverse is refused. See [Type safety](Type-Safety#catalogs-that-mount-other-catalogs).

## Keeping locales in parity

Parity means every locale has the same keys and messages with the same placeholders. typedintl gives you two layers, and you should use both:

1. **Compile time**: check every other language's file against the main language's. A namespace module does it with `satisfies TranslationOf<typeof ns>` (the same keys, each placeholder and each tag); a catalog in code is annotated `LocaleShape<typeof en>` (the same keys). A missing or extra key is a type error, and arrays keep their length.
2. **CI**: `typedintl check` reports missing and extra keys in every catalog module, placeholder and tag mismatches (`icu-parity`), and missing plural categories.

Arrays are the one place where lengths may differ per locale. Declare such an array with `variableList` in the default catalog:

```ts
import { variableList, type LocaleShape } from "@typedintl/core";

const en = { tips: variableList(["Save often", "Use shortcuts"]) } as const;

export const fr: LocaleShape<typeof en> = {
  tips: ["Enregistrez souvent", "Utilisez les raccourcis", "Respirez"],
};
```

Partial translations are normal while a locale is being translated. The runtime falls back through the chain (active locale, BCP 47 parents, `fallbackLocale`, `defaultLocale`) and reports each fallback to `onMissing`, see [Getting started](Getting-Started#defaults-at-a-glance).

## Lazy loading locales and namespaces

With namespace modules, words load per namespace and per locale, and there is no loader to write. `load: namespaces()` is the whole setup:

```ts group="ns"
// src/i18n.ts
import { namespaces } from "@typedintl/core/namespace";
import { defineI18n } from "@typedintl/core/providers/react";
import config from "../typedintl.config";

export const i18n = defineI18n({ config, load: namespaces() });
export const { IntlProvider, useTranslations, useLocale } = i18n;
```

```tsx group="ns"
// src/checkout.tsx
import checkout from "#locales/checkout";
import { i18n, useTranslations } from "./i18n";

export function Checkout() {
  const t = useTranslations(checkout); // suspends until the active locale's words load
  const tPayment = useTranslations(checkout, "payment"); // a subtree
  return (
    <section>
      <h1>{t("title")}</h1>
      <h2>{tPayment("title")}</h2>
    </section>
  );
}

// Outside React: load, then read with the translator it resolves with.
export async function checkoutTitle(): Promise<string> {
  const t = await i18n.intl.loadNamespace(checkout);
  return t("title");
}
```

Rules to design around:

- **Types come from the import.** `t("title")` type-checks against the main language's `defineMessages` words, whether or not a translation has loaded. The import is a handle, not the words: reading `checkout.title` is a type error.
- **The build plugin does the splitting.** `typedintl()` from `@typedintl/cli/vite` and `withTypedintl()` from `@typedintl/cli/next` turn each `#locales/...` import into a handle that loads the active locale's words, so `fr` loads only when someone picks it. On Node without a bundler, run `node --import @typedintl/cli/register`. Without either, a handle carries only the main language's words.
- **Fallbacks load on demand.** A missing key falls back along the locale's chain (BCP 47 parents such as `fr` for `fr-CA`, then the default locale). In the browser, a fallback's words load only when a `t()` falls through to them, so complete catalogs never download them; the server always loads them. `namespaces({ preloadFallbacks: true })` loads them up front, for catalogs that are not complete.
- **Load before rendering what is not a component.** With the Vite plugin, a route's own code outside components (a TanStack Router route's `beforeLoad`, `loader` and `head`, a React Router route's `loader`, `action` and `meta`) loads the namespaces it reads before it runs. In Next.js, `await getTranslations(checkout)` waits for its words. A server handler, a script or a toast from a module no route imports calls `await i18n.intl.loadNamespace(checkout)` (or `i18n.preload(locale, { namespaces })`) first. Until a namespace loads, `t()` reports a `not-loaded` miss and starts loading it.
- **Server rendering.** `createNamespaceSet(i18n)` collects the namespaces a page rendered and `hydrateNamespaces(i18n, state)` gives the browser the same words before it hydrates; `namespacePreloadLinks` from `@typedintl/core/namespace/chunks` hints their files in `<head>`. See the framework guides in the [docs index](Home#integrations).
- **Concurrency and failure.** Concurrent loads of the same namespace share one request, and a failed load rejects and is retried by the next call.

### Whole catalogs in code

With catalogs passed in code (`createIntl`, or `defineI18n({ messages, load })`), the default locale must be inline. It types `t()` and ends every fallback chain, so it is always in your bundle. Every other locale can be `undefined` in `locales` and fetched on demand with `load`, which keeps other languages out of the initial JavaScript.

```ts group="guide"
// src/i18n/intl.ts
import { createIntl } from "@typedintl/core";
import en from "../../locales/en";

export const intl = createIntl({
  defaultLocale: "en",
  locales: { en, fr: undefined, th: undefined },
  // Called as load("fr") for the whole locale (and load("fr", "checkout") by loadNamespace("checkout")).
  load: (locale) => import(`../../locales/${locale}.ts`),
});
```

```ts group="guide"
// src/i18n/usage.ts
import { intl } from "./intl";

// Code splitting by locale: fetch `locales/fr.ts`, then switch.
// fetch without activating (for example on hover of a language menu)
await intl.preloadLocale("fr");
await intl.setLocale("fr"); // fetch if needed, then activate
```

- **Types come from the inline default catalog.** `t("checkout.title")` type-checks because `checkout` is in the default catalog you passed, even when its French translation has not loaded yet. Keep the whole default catalog inline, and lazy-load translations, not the type source. Until a locale loads, `t()` falls back to the default locale and reports the miss to `onMissing`.
- **`load` unwraps the `default` export** of a module. A catalog module that only has a named export (`export const fr = ...`) loads as an empty object, so give lazily loaded catalogs an `export default`.
- **Namespaces by name.** `intl.loadNamespace("settings.profile")` calls `load(locale, "settings.profile")` and merges the result at `settings.profile`, for a catalog split by hand.
- **Bundlers.** A template-literal `import()` makes Vite, webpack and Rollup emit one chunk per matching file. Keep the directory and extension literal in the template, as above, so the bundler can enumerate files.
- **With `defineI18n`, `glob()` builds the loader for you.** `load: glob(import.meta.glob(["./locales/*/*.ts", "!./locales/en/**"]))` loads each locale and namespace by path. Leave the default locale out of the glob, because its barrel is already bundled as `messages`; otherwise Vite reports the dynamic imports as ineffective. `glob()` skips those modules at runtime either way. See [`glob`](Core-Reference#globmodules-options).
- **The whole fallback chain loads.** `setLocale("fr-CA")`, `preloadLocale` and `loadNamespace` also load the lazy catalogs of `fr`, `fallbackLocale` and `defaultLocale`, so fallbacks work as soon as the call resolves.
- **Concurrency and failure.** Concurrent loads of the same locale or namespace share one request, the latest `setLocale` wins, and a failed load rejects and is retried by the next call.
- **Do the loading before rendering.** In React, call `loadNamespace` in a route loader or pass its promise to `useTranslations(namespace, promise)` to suspend, see [React](Integrating-with-React). In Next.js and Node servers, `await` it in the layout or request handler.

### Keep locale types out of the instance module

A `load` function in its own module often wants a `Locale` type. Do not derive it from the instance (`ReturnType<typeof intl.getLocale>`): the instance module imports the loader, the loader's types then depend on the instance, and TypeScript resolves the cycle by widening one side. Keys and `useTranslations` namespaces then collapse to `never` (or `any` with an implicit-any error), far from the real cause.

Declare the locale list and the default catalog in a standalone module that imports nothing from the instance, and derive every type from it:

```ts group="guide"
// i18n/locales.ts
import en from "../locales/en";

export const locales = ["en", "fr", "th"] as const;
export type Locale = (typeof locales)[number];
export { en };
```

```ts group="guide"
// i18n/load.ts
import type { Locale } from "./locales";

// Types come from locales.ts, never from the instance, so there is no cycle.
export const load = (locale: Locale) => import(`../locales/${locale}.ts`);
```

```ts group="guide"
// i18n/intl.ts
import { createIntl } from "@typedintl/core";
import { load } from "./load";
import { en } from "./locales";

export const intl = createIntl({
  defaultLocale: "en",
  locales: { en, fr: undefined, th: undefined },
  load,
});
```

The rule of thumb: types flow from catalogs and locale lists into the instance, never back out of it into modules the instance imports.

## Dynamic keys

Keys built at runtime (`t(`status.${code}`)`) defeat both the compiler and the unused-key check. Prefer one of these typed alternatives, in order:

1. **A lookup object.** Store variants as a map in the catalog and index it with `t.match` or `t.map`. The compiler checks the map name, and the entries are typed individually.

```ts
import { createIntl } from "@typedintl/core";

const en = {
  status: { pending: "Pending", shipped: "Shipped", 404: "Not found" },
} as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

declare const orderStatus: "pending" | "shipped";
intl.t.match("status", orderStatus); // typed: only the existing entries are allowed
intl.t.match("status", 404);
```

2. **A key table with `satisfies`.** When the key depends on an enum, write the mapping once and let `satisfies` check each value against the catalog's keys.

```ts
import { createIntl, type LeafPaths } from "@typedintl/core";

const en = { role: { admin: "Administrator", member: "Member" } } as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

type Role = "admin" | "member";
const roleKeys = {
  admin: "role.admin",
  member: "role.member",
} as const satisfies Record<Role, LeafPaths<typeof en>>;

export const roleLabel = (role: Role) => intl.t(roleKeys[role]);
```

3. **A runtime guard** for keys you cannot enumerate, such as ids from a CMS. `intl.has(key)` checks the fallback chain without formatting:

```ts
import { createIntl } from "@typedintl/core";

const en = { hello: "Hello" } as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

export function labelFor(untrustedKey: string): string {
  return intl.has(untrustedKey as "hello")
    ? intl.t(untrustedKey as "hello")
    : "";
}
```

`typedintl check` resolves what it can: both branches of `t(open ? "menu.close" : "menu.open")`, `const` keys, and the static lead of a template (`` t(`status.${code}`) `` marks every `status.*` key as used). A key it cannot resolve at all, or a `useTranslations(ns)` with a variable namespace, is reported as `dynamic-key` (info) and not checked. For those, tell the CLI which prefixes are built at runtime so they are not reported as unused: `"dynamicPrefixes": ["status.", "role."]`. See [CLI](CLI-Reference#rules).

## Working with translators

Translators and translation management systems (TMS) work with exports, not with your TypeScript. The CLI covers the round trip: `export` reads a locale's catalog modules and writes a PO, XLIFF or JSON file, and `import` merges the translated file back into that locale's modules:

```bash
# A work file for one target language: every namespace of fr, each key below its namespace
# (checkout.title), with the default locale's text as the source. Keys fr lacks are exported
# untranslated, so translators see them.
typedintl export --format xliff --locale fr --out fr.xlf

# After translation, merge it into the fr language files, key by key.
# Untranslated and fuzzy entries are left out (and listed) unless you opt in.
typedintl import --in fr.xlf --locale fr

# Then verify the result like any other change.
typedintl check --fail-on-warnings
```

| Format  | Use it for                                                                              |
| ------- | --------------------------------------------------------------------------------------- |
| `po`    | Gettext-based tools and editors such as Poedit, Weblate and Crowdin's PO support.       |
| `xliff` | Most commercial TMS tools. Carries the source text and the source and target languages. |
| `json`  | Tools that accept flat or nested JSON.                                                  |

Practical advice:

- The **default locale is the source**. Keep it in code under review and send only changed strings to translators.
- Translators edit ICU syntax. Keep messages translatable: whole sentences, plurals and selects inside one message, no concatenation. `icu-parity` then catches a translator dropping `{count}` or a tag.
- New keys reach translators on their own: a key of the default locale that the target locale lacks is exported as an empty PO entry (`msgstr ""`) or an XLIFF target with `state="needs-translation"`, and a declared locale with no files yet exports every source key. A value `export` cannot read without running the module, such as a spread of an import, is left out with a warning.
- `import` edits the language files in place. It replaces the string literals of the keys that changed and adds the missing ones; keys the imported file lacks, comments, constants, spreads, quotes and formatting stay. A namespace with no file in that locale gets one where the `catalogs` pattern puts it, as `{ ... } satisfies TranslationOf<typeof ns>`. When a changed key is not a literal, or a file does not parse, it stops before writing anything. Exporting a locale and importing the file back leaves the files byte for byte.
- One file at a time: `--in` and `--source` of `export` take one language file (`.ts`, `.js`), and `import --out <file.ts>` writes one language file. When translators worked from an older export, `import --base <ref>` imports only the keys they changed since that git revision. See [CLI](CLI-Reference#typedintl-export-and-import).
- `import` never turns a gap into a translation. An empty PO `msgstr`, an XLIFF unit without a usable `<target>` (or in a `new` / `needs-*` state) and a fuzzy entry (PO `#, fuzzy`, XLIFF `needs-review-*`) are left out and listed, so the key stays missing: the runtime falls back to another locale and `typedintl check` reports `missing-key`. Pass `--include-fuzzy` to accept fuzzy entries, or `--source-fallback` to fill gaps with the source text.
- Run `typedintl check` on the pull request that imports translations. A missing key, an unknown placeholder or a missing plural category fails the build before it ships. See [CI](CI).

## Precompiling ICU for production

The ICU parser is most of the size of `@typedintl/core/syntax/icu`. With Vite or Next.js, the build plugins (`typedintl()` from `@typedintl/cli/vite`, `withTypedintl()` from `@typedintl/cli/next`) precompile every catalog module as it is bundled and leave the parser out of the bundle, with nothing generated on disk. Your code keeps `icuSyntax`, and `t()` keeps the same types. Without a plugin, `icuSyntax` parses each message the first time it formats it and formats as fast afterwards; the parser then stays in the bundle.

Messages that come from outside your catalog modules (a TMS delivering strings at runtime) are not precompiled. Put the modules that format them in the plugin's `exclude` option so they keep the parser. The full walk-through is in [Message syntax](Message-Syntax#precompiling-icu-messages).

## Build-verified catalogs

Every catalog module the build plugins (`typedintl()` from `@typedintl/cli/vite`, `withTypedintl()` from `@typedintl/cli/next`) see is checked for keys named `__proto__`, `constructor` or `prototype`, in any form (an identifier, a string, a computed literal, a method or accessor, inside arrays, at any depth). Such a key fails the build with an `UnsafeCatalogKeyError` naming the key, the file, the line and the column. This happens for every syntax (`simple`, `icu`, `i18next`) and with `precompile: false` too.

A catalog the build can prove holds exactly what it checked is then marked with `trustedCatalog` (from `@typedintl/core/trust`, a tiny entry, so catalog chunks never import the whole `@typedintl/core`). Loading a marked catalog into an empty slot stores it as it is, without the runtime key scan (an 8k-key locale took about 0.5 ms to scan). The plugins mark a TypeScript or JavaScript module whose default export and exported `const` objects are built only from literals (strings, numbers, booleans, `null`, template literals without substitutions, arrays and object literals without computed keys, methods or `__proto__:`), other such top-level `const`s and `JSON.parse("…")`, and that runs nothing else. Besides those `const`s and exports, it may hold type declarations, type-only imports, `export { … }` lists of its own bindings and an import of `defineMessages` from `@typedintl/core`; every `const` initializer is evaluated at build time, used or not. Both namespace forms qualify: `export default defineMessages({ ... })` and `export default { ... } satisfies TranslationOf<typeof ns>`. A namespace's words keep their module's mark when the Vite plugin writes them into the words file a page fetches.

What is not marked keeps the runtime check, which drops unsafe keys:

- a module with another value import, a re-export, a spread of an import, a function call (`composeCatalogs`, `Object.freeze`), a `let`, a top-level statement, or a `const` whose initializer the build cannot evaluate (an IIFE, `Object.assign`, `await import()`, `fetch`), since that code runs when the module loads and could change an exported object after the check;
- a value nested deeper than 64 levels, which is not verified;
- a file outside the `catalogs` globs, inside `node_modules`, or imported with a query (`?raw`, `?url`);
- data a loader fetches or parses at runtime, and catalogs passed to `createIntl({ locales })` directly (those are not scanned either; keep the unsafe key names out of them too).

The runtime scan also stops at 64 levels: a loaded catalog nested deeper (or one that contains itself) is copied without what lies past that depth or past the cycle.

`trustedCatalog(catalog)` is public, for build tools of your own: it returns its argument, marked. Pass it only objects built from source your build checked, never data from `fetch`, `JSON.parse`, storage or user input. The mark is permanent and follows the object, not its contents, so never mutate a marked catalog. In production a key added later is stored unchecked, and lookups already memoized for the stored catalog keep their old answers. In development (`NODE_ENV` is not `"production"`) loading still scans a marked catalog and throws if it holds an unsafe key. A marked catalog loaded where data already exists (a namespace merged into a loaded locale) is merged and sanitized like any other.
