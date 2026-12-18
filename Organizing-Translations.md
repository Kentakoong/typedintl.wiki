This guide answers the questions every project asks once it has more than one screen: where do translation files live, how deep may keys nest, how do I split a big catalog, when do I load locales lazily, and how do translators fit in. The rules below are what typedintl's types and the `@typedintl/core` CLI both understand, so following them keeps `tsc` and `typedintl check` in agreement.

Contents: [file layouts](#file-layouts), [JSON or TypeScript](#json-or-typescript-catalogs), [nesting depth](#nesting-and-key-depth), [key naming](#key-naming), [plurals and selects](#plurals-and-selects), [shared and feature namespaces](#shared-and-feature-namespaces), [composeCatalogs](#composing-catalogs), [locale parity](#keeping-locales-in-parity), [lazy loading](#lazy-loading-locales-and-namespaces), [dynamic keys](#dynamic-keys), [translators and TMS](#working-with-translators), [ICU precompilation](#precompiling-icu-for-production), [build-verified catalogs](#build-verified-catalogs).

## File layouts

Pick one of three layouts. All of them work with `createIntl`, with `typedintl check` and with the export/import commands.

### One file per locale

Best for small apps (up to a few hundred messages).

```text
locales/
  en.json
  fr.json
  th.json
```

```json
{
  "nav": { "home": "Home", "about": "About" },
  "checkout": { "title": "Checkout", "pay": "Pay now" }
}
```

The CLI's default `catalogs` pattern (`locales/**/*.{json,ts,mts,js,mjs}`) already matches this. The locale is the file name.

### One folder per locale, one file per namespace

Best for medium and large apps and for lazy loading. A namespace is a top-level slice of the catalog, owned by one feature or team.

```text
locales/
  en/
    common.json
    checkout.json
    settings/
      profile.json
  fr/
    common.json
    checkout.json
    settings/
      profile.json
```

The file path **is** the namespace, and the file contains the bare messages, without repeating the namespace:

```json
{ "title": "Checkout", "pay": "Pay now" }
```

That file is `locales/en/checkout.json`, and its messages are the keys `checkout.title` and `checkout.pay`. `locales/en/settings/profile.json` becomes `settings.profile.*`. A file named `index.json` contributes no namespace, so use `locales/en/index.json` for messages that live at the root. The CLI infers locale and namespace from the path in exactly this way, and `intl.loadNamespace("settings.profile", "fr")` merges a file at the same dotted path at runtime.

### Colocated feature catalogs

Keep a feature's copy next to its code and let each file name its own top-level key:

```text
src/features/
  cart/
    cart.tsx
    en.json
    fr.json
  auth/
    auth.tsx
    en.json
    fr.json
```

```json
{ "cart": { "title": "Cart", "items": "{count, plural, one {# item} other {# items}}" } }
```

Here the file wraps its own `cart` key, because nothing in the path supplies a namespace. Tell the CLI which files belong to which locale with the map form of `catalogs`:

**`typedintl.config.json`**

```json
{
  "defaultLocale": "en",
  "locales": ["en", "fr"],
  "catalogs": {
    "en": "src/features/*/en.json",
    "fr": "src/features/*/fr.json"
  },
  "include": ["src/**/*.{ts,tsx}"]
}
```

Combine the fragments with [`composeCatalogs`](#composing-catalogs) or, with a bundler that supports `import.meta.glob`, load them lazily. Two features must not define the same top-level key: later fragments silently win in `composeCatalogs`.

### Which layout?

| Situation                                                 | Layout                                |
| --------------------------------------------------------- | ------------------------------------- |
| Under about 300 messages, one team                        | One file per locale                   |
| Several teams, lazy loading, or a TMS with per-file units | Folder per locale, file per namespace |
| Feature teams own their code and copy                     | Colocated feature catalogs            |

You can start with a single file and split it later: the keys do not change when a file `locales/en.json` becomes `locales/en/index.json` plus `locales/en/checkout.json` (move `checkout` out of `index.json`, drop the wrapping key).

## JSON or TypeScript catalogs

Both are first-class, but they differ in what the compiler can verify.

| Question                                | TypeScript catalog (`as const`)            | JSON catalog                                                                            |
| --------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------------- |
| Keys checked by `tsc`                   | Yes                                        | Yes, when the object is passed to `createIntl` (keys are in the type)                   |
| Parameters checked by `tsc`             | Yes (`"Hello {name}"` requires `{ name }`) | **No.** `resolveJsonModule` widens every message to `string`                            |
| Parameters checked by `typedintl check` | Yes                                        | Yes: `missing-param` and `unknown-param` compare each call site with the default locale |
| Locale parity checked by `tsc`          | Yes, with `LocaleShape<typeof en>`         | No. Use `typedintl check` (`missing-key`, `extra-key`, `icu-parity`)                    |
| Translators and TMS tools               | Awkward (code)                             | Natural: export/import map to PO, XLIFF and JSON                                        |
| Comments, shared constants              | Yes                                        | No                                                                                      |
| Lazy loading with `load`                | Needs `export default` (see below)         | `import()` works as is                                                                  |
| ICU precompiled by the build plugins    | Yes, when read statically                  | Yes                                                                                     |

A pattern that works well for most teams:

- Write the **default locale as a TypeScript `as const` catalog**. It is the source of truth: `t()` is typed from it, parameters are exact and your editor autocompletes keys.
- Keep **other locales as JSON** (what translators and TMS tools produce) and load them lazily, or write them as `LocaleShape<typeof en>` TypeScript modules if you want compile-time parity.
- Run `typedintl check` in CI (see [CI](CI)) to cover what types cannot: JSON parity, placeholder mismatches and plural categories.

If you start from JSON and want exact parameter types, `typedintl migrate --from json --to ts` writes `as const` modules. See [Migrating](Migrating-to-typedintl).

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

Two details matter for TypeScript catalogs:

- `load` unwraps the `default` export of a module. A catalog module that only has a named export (`export const en = ...`) loads as an empty object, so give lazily loaded catalogs an `export default`.
- The CLI reads a TypeScript catalog statically from **one file**: the `default` export, or else the first exported `const`. It follows variables, spreads and `composeCatalogs(...)` or `variableList(...)` calls within that file, but it does not follow imports. Point `catalogs` at the files that hold the literals, not at a barrel that re-exports them.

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

In components, scope with the namespace so keys stay short: `useTranslations("checkout")` (React) or `getTranslations("checkout")` (Next.js).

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

In a real project each fragment lives in its feature folder (`src/features/cart/messages.en.ts`). Keep the top-level keys disjoint, because a later fragment replaces an earlier one at the same key. The CLI reads `composeCatalogs(a, b)` when `a` and `b` are variables of the same file.

### Sharing a catalog between packages

A shared package can ship its own catalog and let each app mount it at the same paths. The app's instance (over the wider catalog) is assignable to the shared code's type (over the narrower one), also through a generic receiver, so the shared code needs no cast. The reverse is refused. See [Type safety](Type-Safety#catalogs-that-mount-other-catalogs).

## Keeping locales in parity

Parity means every locale has the same keys and messages with the same placeholders. typedintl gives you two layers, and you should use both:

1. **Compile time**: annotate every non-default locale with `LocaleShape<typeof en>`. A missing or extra key is a type error, and arrays keep their length.
2. **CI**: `typedintl check` reports missing and extra keys in JSON catalogs, placeholder and tag mismatches (`icu-parity`), and missing plural categories.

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

The default locale must be inline. It types `t()` and ends every fallback chain, so it is always in your bundle. Every other locale can be `undefined` in `locales` and fetched on demand with `load`, which keeps other languages out of the initial JavaScript.

```ts group="guide"
// src/i18n/intl.ts
import { createIntl } from "@typedintl/core";
import en from "../../locales/en";

export const intl = createIntl({
  defaultLocale: "en",
  locales: { en, fr: undefined, th: undefined },
  // Called as load("fr") for the whole locale, or load("fr", "checkout") for one namespace.
  // The import attribute is required for JSON in Node ESM; Vite, webpack and Rollup accept it too.
  load: (locale, namespace) =>
    import(
      `../../locales/${locale}/${namespace ? namespace.replaceAll(".", "/") : "index"}.json`,
      {
        with: { type: "json" },
      }
    ),
});
```

How the two shapes are used:

```ts group="guide"
// src/i18n/usage.ts
import { intl } from "./intl";

// Code splitting by locale: fetch `locales/fr/index.json`, then switch.
// fetch without activating (for example on hover of a language menu)
await intl.preloadLocale("fr");
await intl.setLocale("fr"); // fetch if needed, then activate

// Code splitting by namespace: fetch `locales/fr/checkout.json` when the checkout route opens
// and merge it at "checkout". Bare messages in the file, no wrapper.
await intl.loadNamespace("checkout"); // active locale
await intl.loadNamespace("checkout", "fr"); // explicit locale
```

Rules to design around:

- **Types come from the inline default catalog.** `t("checkout.pay")` type-checks because `checkout` is in the default catalog you passed, even when its French translation has not loaded yet. Keep the whole default catalog inline (it is the smallest one to keep), and lazy-load translations, not the type source. Until a namespace loads, `t()` falls back to the default locale and reports the miss to `onMissing`.
- **Namespaces map to file paths.** `loadNamespace("settings.profile")` calls `load(locale, "settings.profile")` and merges the result at `settings.profile`. The `replaceAll(".", "/")` above maps it to `locales/fr/settings/profile.json`.
- **Bundlers.** A template-literal `import()` makes Vite, webpack and Rollup emit one chunk per matching file. Keep the directory and extension literal in the template, as above, so the bundler can enumerate files.
- **With `defineI18n`, `glob()` builds this loader for you.** `load: glob(import.meta.glob(["./locales/*/*.ts", "!./locales/en/**"]))` loads each locale and namespace by path. Leave the default locale out of the glob, because its barrel is already bundled as `messages`; otherwise Vite reports the dynamic imports as ineffective. `glob()` skips those modules at runtime either way. See [`glob`](Core-Reference#globmodules-options).
- **A catalog module loaded this way needs a `default` export** (JSON modules already have one). Only the default export is merged.
- **JSON needs an import attribute outside bundlers.** Node ESM (server rendering, tests, scripts) rejects `import("./x.json")` without `{ with: { type: "json" } }`. Alternatively, write the lazily loaded catalogs as `.ts` modules with a default export.
- **The whole fallback chain loads.** `setLocale("fr-CA")`, `preloadLocale` and `loadNamespace` also load the lazy catalogs of `fr`, `fallbackLocale` and `defaultLocale`, so fallbacks work as soon as the call resolves.
- **Concurrency and failure.** Concurrent loads of the same locale or namespace share one request, the latest `setLocale` wins, and a failed load rejects and is retried by the next call.
- **Do the loading before rendering.** In React, call `loadNamespace` in a route loader or pass its promise to `useTranslations(namespace, promise)` to suspend, see [React](Integrating-with-React). In Next.js and Node servers, `await` it in the layout or request handler. See the framework guides in the [docs index](Home#integrations).
- **Hundreds of namespaces?** [Split namespaces](Split-Namespaces-Reference) (`@typedintl/core/split`) make every namespace module its own chunk: routes preload what they render, and the server sends that list so the browser hydrates with the same namespaces.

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
export const load = (locale: Locale, namespace?: string) =>
  import(`../locales/${locale}/${namespace ?? "index"}.json`, {
    with: { type: "json" },
  });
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

Translators and translation management systems (TMS) work with exports, not with your TypeScript. The CLI covers the round trip for JSON catalogs, flattening nested objects to dotted keys and unflattening them again:

```bash
# Source strings and a work file for one target language (XLIFF carries the source text).
# Keys of en.json that fr.json lacks are exported untranslated, so translators see them.
typedintl export --format xliff --locale fr --default-locale en \
  --source locales/en.json --in locales/fr.json --out fr.xlf

# After translation, bring it back; keys keep their nesting.
# Untranslated and fuzzy entries are left out (and listed) unless you opt in.
typedintl import --format xliff --in fr.xlf --out locales/fr.json

# Then verify the result like any other change.
typedintl check --fail-on-warnings
typedintl compile    # only if you ship precompiled ICU messages
```

| Format  | Use it for                                                                                   |
| ------- | -------------------------------------------------------------------------------------------- |
| `po`    | Gettext-based tools and editors such as Poedit, Weblate and Crowdin's PO support.            |
| `xliff` | Most commercial TMS tools. Carries the source text and the source and target languages.      |
| `json`  | Tools that accept flat or nested JSON. `import --flat` keeps dotted keys instead of nesting. |

Practical advice:

- The **default locale is the source**. Keep it in code (or JSON) under review and send only changed strings to translators.
- Translators edit ICU syntax. Keep messages translatable: whole sentences, plurals and selects inside one message, no concatenation. `icu-parity` then catches a translator dropping `{count}` or a tag.
- The CLI reads **JSON** for export and import. If the default locale is a TypeScript catalog, export from a JSON copy, or keep every locale as JSON and use `typedintl migrate --from json --to ts --out <dir>` to generate typed modules from it in CI.
- Export with `--source` so new keys reach translators: they appear as empty PO entries (`msgstr ""`) or XLIFF targets with `state="needs-translation"`.
- `import` never turns a gap into a translation. An empty PO `msgstr`, an XLIFF unit without a usable `<target>` (or in a `new` / `needs-*` state) and a fuzzy entry (PO `#, fuzzy`, XLIFF `needs-review-*`) are left out and listed, so the key stays missing: the runtime falls back to another locale and `typedintl check` reports `missing-key`. Pass `--include-fuzzy` to accept fuzzy entries, or `--source-fallback` to fill gaps with the source text.
- Run `typedintl check` on the pull request that imports translations. A missing key, an unknown placeholder or a missing plural category fails the build before it ships. See [CI](CI).

## Precompiling ICU for production

The ICU parser is most of the size of `@typedintl/core/syntax/icu`. With Vite or Next.js, the build plugins (`typedintl()` from `@typedintl/cli/vite`, `withTypedintl()` from `@typedintl/cli/next`) precompile every catalog module, TypeScript or JSON, as it is bundled and drop the parser, with nothing generated on disk. Without them, because your catalogs are known at build time, parse them once with `typedintl compile` and ship only the 3.4 KB evaluator (`createICURuntimeSyntax` from `@typedintl/core/syntax/icu/runtime`). `t()` keeps the same types. Add `typedintl compile` before your build, and `typedintl compile --check` in CI so a catalog edit without recompilation fails the build.

Messages that come from outside your repository (a TMS delivering strings at runtime) are not in the compiled map, so either recompile when they change or pass `parse: parseICU` as a fallback. The full walk-through is in [Message syntax](Message-Syntax#precompiling-icu-messages) and [CI](CI#keep-precompiled-icu-messages-fresh).

## Build-verified catalogs

Every catalog the build plugins (`typedintl()` from `@typedintl/cli/vite`, `withTypedintl()` from `@typedintl/cli/next`) see is checked for keys named `__proto__`, `constructor` or `prototype`, in any form (an identifier, a string, a computed literal, a method or accessor, inside arrays, at any depth of JSON). Such a key fails the build with an `UnsafeCatalogKeyError` naming the key, the file, the line and the column. This happens for every syntax (`simple`, `icu`, `i18next`) and with `precompile: false` too.

A catalog the build can prove holds exactly what it checked is then marked with `trustedCatalog` (from `@typedintl/core/trust`, a tiny entry, so catalog chunks never import the whole `@typedintl/core`). Loading a marked catalog into an empty slot stores it as it is, without the runtime key scan (an 8k-key locale took about 0.5 ms to scan). The plugins mark:

- a JSON catalog (the module the plugin emits, or Vite's own JSON module when its default export is provably the JSON's value);
- a TypeScript or JavaScript module whose default export and exported `const` objects are built only from literals (strings, numbers, booleans, `null`, template literals without substitutions, arrays and object literals without computed keys, methods or `__proto__:`), other such top-level `const`s and `JSON.parse("…")`, and that runs nothing else: besides type declarations, type-only imports and `export { … }` lists of its own bindings, it has no statement other than those `const`s and exports, and every `const` initializer is evaluated at build time, used or not.

What is not marked keeps the runtime check, which drops unsafe keys:

- a module with a value import, a re-export, a spread of an import, a function call (`composeCatalogs`, `Object.freeze`), a `let`, a top-level statement, or a `const` whose initializer the build cannot evaluate (an IIFE, `Object.assign`, `await import()`, `fetch`), since that code runs when the module loads and could change an exported object after the check;
- a value nested deeper than 64 levels, which is not verified;
- a file outside the `catalogs` globs, inside `node_modules`, or imported with a query (`?raw`, `?url`);
- data a loader fetches or parses at runtime, and catalogs passed to `createIntl({ locales })` directly (those are not scanned either; keep the unsafe key names out of them too).

The runtime scan also stops at 64 levels: a loaded catalog nested deeper (or one that contains itself) is copied without what lies past that depth or past the cycle.

`trustedCatalog(catalog)` is public, for build tools of your own: it returns its argument, marked. Pass it only objects built from source your build checked, never data from `fetch`, `JSON.parse`, storage or user input. The mark is permanent and follows the object, not its contents, so never mutate a marked catalog. In production a key added later is stored unchecked, and lookups already memoized for the stored catalog keep their old answers. In development (`NODE_ENV` is not `"production"`) loading still scans a marked catalog and throws if it holds an unsafe key. A marked catalog loaded where data already exists (a namespace merged into a loaded locale) is merged and sanitized like any other.

