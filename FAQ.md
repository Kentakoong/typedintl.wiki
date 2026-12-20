Short answers, with a link to where the detail lives. For error messages and setup problems see [Troubleshooting](Troubleshooting).

## Design

### Why do I have to write `as const`?

TypeScript only keeps the exact text of a string when the object is `as const` (or otherwise literal). Without it `{ greeting: "Hello {name}" }` has the type `{ greeting: string }`, so the compiler cannot see the `{name}` placeholder. Keys are still checked; parameters are not. Write the default catalog with `as const` and type every other locale with `LocaleShape<typeof en>`; the second rule makes a missing or extra key a compile error. See [Getting started](Getting-Started#typing-rules-for-catalogs) and the decision record.

### Do I need code generation or a build plugin?

No. There is no generator, watch process, plugin or generated `.d.ts`. TypeScript computes keys and parameters from your catalog objects, so it works with any bundler and runtime.

### JSON or TypeScript catalogs?

Catalogs are `.ts` or `.js` modules, never JSON: that is where the compiler can read the message text, so it checks params. A JSON import widens every message to `string`. If your translators or tooling use JSON, PO or XLIFF, `typedintl export` and `typedintl import` convert between those and your modules, and `typedintl migrate --from json` converts a JSON catalog once. See [Organizing translations](Organizing-Translations).

### Which message syntax should I use?

Start with the default **simple** syntax (`{name}` placeholders and `<tag>` rich text) if you have no plurals beyond a few `t.match` cases. Use **ICU** (`@typedintl/core/syntax/icu`) for plurals, selects and formatted numbers and dates; the Vite and Next.js build plugins precompile it to keep the parser out of the bundle. Use **i18next** syntax (`{{name}}`, `_one`/`_other` keys) when migrating an i18next catalog. See [Message syntax](Message-Syntax).

### Why does `t()` return the key for a missing translation?

Because a missing message at runtime means the catalog and the code drifted, and a blank or a crash is worse than a visible key: the key is searchable, obvious to testers and safe to render. Set `missing: "empty"` or a function to change it, and use `onMissing` to log. Types and `typedintl check` catch most misses long before runtime. See the decision record and [Defaults at a glance](Getting-Started#defaults-at-a-glance).

### How deep can keys nest?

Eight levels are typed by default (`maxDepth` in [`Register`](Core-Reference#types) raises it). Below that, the key union contains a visible `[typedintl] nesting deeper than 8 levels is not typed` marker instead of silently losing keys. Most catalogs stay within three or four levels. See [Troubleshooting](Troubleshooting#nesting-deeper-than-8-levels-is-not-typed).

### Can I build keys dynamically?

Yes, with a cast or by narrowing to a union of literal keys (``t(`language.${locale}`)`` type-checks when `locale` is a union of literals). Fully dynamic keys cannot be checked by the compiler; use `intl.has(key)` to test existence, and list the prefixes in `dynamicPrefixes` so `typedintl check` does not report them as unused. See [Organizing translations](Organizing-Translations#dynamic-keys).

### Is it ESM only?

Yes: the packages ship ESM only, with no CommonJS build. Node 22.12 or newer is required, and on those versions CommonJS code can still `require()` every entry point, because Node loads ES modules through `require()` (the release checks test this for every subpath). In ESM code, use `"type": "module"` or a bundler.

## Size and performance

### How big is it?

Every feature is a separate subpath import that you only pay for when you import it: the core `createIntl` is a few kilobytes gzipped, the React bindings add little on top, and the ICU syntax costs most with its parser and much less precompiled. The measured size of every entry is in the [README](https://github.com/Kentakoong/typedintl/blob/main/README.md#subpath-exports), and CI enforces a budget per entry with `pnpm check:sizes`.

### Is ICU too heavy for the browser?

Most of the ICU entry is the message parser. With the Vite or Next.js build plugin, the catalogs are parsed at build time: the parser stays out of the bundle and messages format identically. See [Precompiling ICU messages](Message-Syntax#precompiling-icu-messages).

### Type-checking got slow. What do I do?

Scope `t` (`t.scope("checkout")`, `useTranslations("checkout")`) so keys are checked against one subtree, keep messages simple, and split catalogs by feature with `composeCatalogs`. [Troubleshooting](Troubleshooting#type-checking-is-slow) has the measurement steps.

## Rendering

### Does it work with server rendering and hydration?

Yes. The locale must be the same on the server and the client for the first render: take it from the URL (or a cookie read on the server) and pass it to the provider. Relative times need a shared `now`, and dates in messages a fixed `timeZone` (`createIntl({ timeZone })`, `defineI18n({ timeZone })` or `<IntlProvider timeZone>`). See [SSR and hydration](Integrating-with-Next.js#ssr-and-hydration) and [Formatting](Formatting#server-rendering-and-hydration).

### Does it support React Server Components and the Next.js App Router?

Yes: `@typedintl/core/providers/next` resolves to a server build in Server Components (`getTranslations`, `getLocale`, `setRequestLocale`) and to a client build elsewhere (`useTranslations`, `IntlProvider`), with the same export names. See [Next.js](Integrating-with-Next.js).

### Do I have to put the locale in the URL?

No. `prefixMode: "never"` plus a cookie or header is supported; the trade-offs are explained in [Without locale-prefixed routing](Integrating-with-Next.js#without-locale-prefixed-routing). For public sites, a locale in the URL is better for SEO.

### Which frameworks and runtimes work?

The core, `intl`, `errors`, `forms`, `seo` and the syntaxes are framework independent and use standard `Intl` and Web APIs. Providers exist for React and Next.js; TanStack Start, Vite, Hono, Express and Fastify have [guides](Home#integrations). `runWithLocale` and `createLocaleMiddleware` use `AsyncLocalStorage`, so they need a runtime that provides it (Node, Bun, Deno with Node compatibility, Cloudflare Workers with `nodejs_compat`). The rest of `@typedintl/core/server` is plain `Request`/`Headers` code.

### How do I load locales lazily?

Pass `load` to `createIntl` and call `intl.setLocale(locale)` or `intl.preloadLocale(locale)`; namespaces load with `loadNamespace`. Each call loads the locale's whole fallback chain (`de-AT`, `de`, `fallbackLocale`, `defaultLocale`). Make sure the locale is loaded before hydration; in Next.js, `getMessages()` on the server and `<IntlProvider messages>` send only the active locale's catalog to the client. See [Organizing translations](Organizing-Translations#lazy-loading-locales-and-namespaces).

## Workflow

### How do I add a locale?

Add it to `locales` (in `typedintl.config.ts` with namespace modules) and to your route and detection configuration, then add its files: with namespace modules, one `{ ... } satisfies TranslationOf<typeof ns>` file per namespace (`typedintl import --locale <tag>` creates the missing ones from a translated file); with catalogs in code, a catalog typed with `LocaleShape<typeof en>`. The compiler lists every missing key. `typedintl check` reports missing keys, placeholder mismatches and missing plural categories for it.

### How do translators work with typedintl?

Export a catalog to PO or XLIFF with `typedintl export`, translate it in your tool, and import it back with `typedintl import`. The round trip keeps keys and nesting intact. See [Working with translators](Organizing-Translations#working-with-translators) and the [CLI reference](CLI-Reference#typedintl-export-and-import).

### How do I test components that use translations?

Use `createTestIntl` and wrap the component in an `IntlProvider`; assert on `intl.missing` to catch missing keys. See [Testing](Testing).

### How do I translate API errors and form validation?

`@typedintl/core/errors` turns RFC 9457, GraphQL, gRPC-Web, tRPC/Zod and plain `{ code }` errors into translated messages; `@typedintl/core/forms` does the same for Zod, Valibot, React Hook Form, TanStack Form and Conform. See [API errors](Integrating-with-API-Errors) and [Forms](Integrating-with-Forms).

## Comparisons

These are summaries of design differences. For a side-by-side table of features, speed, size and type-checking cost, measured by the benchmark harness, see [How typedintl compares](How-typedintl-Compares). Each library evolves, so check its own docs for the current state.

### How is it different from i18next and react-i18next?

i18next is a runtime-first framework with a large plugin ecosystem; typing it is an opt-in layer on top (resource type augmentation). typedintl is type-first: keys and parameters come from your catalog objects with no augmentation, there are no plugins to configure, and the runtime is small. You can keep i18next-style catalogs (`{{name}}`, `_one`/`_other`) through `@typedintl/core/syntax/i18next`, or convert them to ICU with `typedintl migrate`. See [Migrating](Migrating-to-typedintl#from-i18next-and-react-i18next).

### How is it different from next-intl?

Both use ICU messages and both support the App Router. next-intl is Next.js specific and gets its types from a global message declaration; typedintl derives them from the instance you create, is usable outside Next.js (React, Node, any framework), and adds a CLI that checks catalogs in CI. API names are close (`useTranslations`, `getTranslations`, `setRequestLocale`). See [Migrating](Migrating-to-typedintl#from-next-intl).

### How is it different from react-intl (FormatJS) and Lingui?

react-intl and Lingui extract messages from source code at build time (a CLI plus a compiler or babel/SWC plugin), so the source text (or an id generated from it) is the key. typedintl goes the other way: the catalog is the source of truth, there is no extraction or plugin step, and the compiler checks every call. If you prefer messages written inline in components, an extraction-based library fits that style better. See [Migrating](Migrating-to-typedintl#from-react-intl-formatjs).

### Can I use it alongside another i18n library while I migrate?

Yes. Convert one namespace at a time: both libraries can run side by side because each typedintl instance is isolated and holds its own locale state. See [Migrating](Migrating-to-typedintl).
