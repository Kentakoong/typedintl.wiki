typedintl is a type-safe i18n library for TypeScript with no code generation: your catalogs are plain objects and TypeScript infers every key and parameter from them. These pages are for developers adding typedintl to an application (React, Next.js, TanStack Start or a Node server) and for teams that keep translations in files and work with translators.

New here? Read [Getting started](Getting-Started), then the guide for the thing you are building. Coming from another library? Start with [Migrating](Migrating-to-typedintl).

## Quick start

```bash
pnpm add @typedintl/core
# optional: the CI checker and migrator
pnpm add -D @typedintl/cli
```

```tsx
// i18n.ts
import { defineI18n } from "@typedintl/core/providers/react";
export const { IntlProvider, useTranslations, useLocale } = defineI18n({
  messages: { hello: "Hello, {name}!" }, // default locale "en", built-in simple syntax
  load: { de: { hello: "Hallo, {name}!" } },
});

// App.tsx
import { IntlProvider, useTranslations } from "./i18n";
function Hello() {
  const t = useTranslations();
  return <p>{t("hello", { name: "Ada" })}</p>;
}
export const App = () => (
  <IntlProvider>
    <Hello />
  </IntlProvider>
);
```

`t("hello")` without `name` is a compile error, and so is a misspelled key. Continue with [Getting started](Getting-Started).

## Table of contents

### Getting started

- [Getting started](Getting-Started): install, first catalog, first `t()`, the `as const` rule and the runtime defaults
- [Migrating](Migrating-to-typedintl): from next-intl, i18next and react-i18next, react-intl
- [FAQ](FAQ): why `as const`, why catalogs are TypeScript modules and not JSON, bundle size, SSR, comparisons with other libraries
- [Troubleshooting](Troubleshooting): limits, runtime messages, slow type-checking, module setup

### Guides

- [Organizing translations](Organizing-Translations): file layouts, namespaces, plurals, lazy loading, TMS workflow, ICU precompilation
- [Message syntax](Message-Syntax): simple, ICU and i18next syntax, parameter inference, plurals per locale, rich text
- [Type safety](Type-Safety): exact params, `Register`, typed routes, `msg` descriptors, reading type errors
- [Formatting](Formatting): dates, numbers, currency, relative time, lists, plurals per locale and rich text
- [Locale detection and routing](Locale-Detection-and-Routing): detecting the locale, locale redirects, cookies and `Vary`, other tabs, localized routes, `hreflang`, sitemaps
- [Testing](Testing): `createTestIntl`, components with providers, missing-key assertions, snapshots, the CLI in CI
- [CI](CI): running the checker in CI, SARIF and the error contract checks

### Integrations

- [React](Integrating-with-React): `createReactIntl`, `createReactI18n`, hooks, `T`, Suspense (framework independent)
- [React with Vite](Integrating-with-React-and-Vite): a client-rendered SPA
- [Next.js](Integrating-with-Next.js): the App Router with server and client components, a proxy, localized `Link`
- [TanStack Start](Integrating-with-TanStack-Start): SSR, server functions and routing
- [Node servers](Integrating-with-Node-Servers): Hono, Express and plain Node
- [Forms](Integrating-with-Forms): React Hook Form, TanStack Form, Conform, Zod and Valibot

### Reference

- [Core](Core-Reference): `@typedintl/core` and `@typedintl/core/config`
- [Split namespaces](Split-Namespaces-Reference): loading only the namespaces a page renders, preloading, server rendering and hydration
- [Formatters](Formatters-Reference): `@typedintl/core/intl`
- [Server](Server-Reference): `@typedintl/core/server` and `@typedintl/core/server/hono`
- [SEO](SEO-Reference): `@typedintl/core/seo`: localized routes, `hreflang`, sitemaps, locale names
- [Syntaxes](Syntax-Reference): ICU (with its runtime registry and build-time entries) and i18next
- [React](React-Reference): `@typedintl/core/providers/react` and `@typedintl/core/providers/tanstack-start`
- [Next.js](Next.js-Reference): `@typedintl/core/providers/next` and `@typedintl/core/providers/next/proxy`
- [Forms](Forms-Reference): `@typedintl/core/forms`
- [CLI](CLI-Reference): commands, flags, config schema, rules, exit codes

### Error contract

- [Error contract guide](Error-Contract): one typed registry of API error codes for the server (`createProblems`, RFC 9457) and the client (`createErrorClient`, `useErrorClient`)
- [Errors reference](Errors-Reference): `@typedintl/core/errors`
- [API errors](Integrating-with-API-Errors): RFC 9457, tRPC, GraphQL, gRPC-Web and the message-key convention
- [Go](Error-Contract-in-Go): `gen errors --lang go`, typed constructors and `WriteProblem` for `net/http`, Gin and Echo
- [Python](Error-Contract-in-Python): `gen errors --lang py`, stdlib-only constructors and `problem_response` for FastAPI

### Comparisons

- [How typedintl compares](How-typedintl-Compares): what typedintl does better than i18next, react-intl, next-intl, Lingui, Paraglide JS and typesafe-i18n, and where they win
- [Benchmarks](https://github.com/Kentakoong/typedintl/blob/main/benchmarks/README.md): methodology and results (lives in the repository)

## Reference entry points

One page per entry point: signatures, option tables with defaults and short examples.

| Import                                                   | Page                                                                                                             |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `@typedintl/core`                                              | [Core](Core-Reference): `defineI18n`, `glob`, `createIntl`, `IntlInstance`, `IntlOf`, `t`, `msg`, `messagesOf` |
| `@typedintl/core/config`                                       | [Core](Core-Reference#typedintlconfig): `defineConfig` for `typedintl.config.ts`                         |
| `@typedintl/core/intl`                                         | [Formatters](Formatters-Reference)                                                                                  |
| `@typedintl/core/namespace`, `.../namespace/chunks`            | [Split namespaces](Split-Namespaces-Reference): `namespaces()`, server rendering, hydration and preload hints    |
| `@typedintl/core/trust`                                        | [Core](Core-Reference): `trustedCatalog`                                                                         |
| `@typedintl/core/server`                                       | [Server](Server-Reference): locale detection and redirects, request scope, `Vary`                             |
| `@typedintl/core/server/hono`                                  | [Server](Server-Reference#typedintlcoreserverhono): Hono `i18nMiddleware`                                         |
| `@typedintl/core/seo`                                          | [SEO](SEO-Reference): localized routes, `hreflang`, sitemaps, `lang` and `dir`, `getLocaleName`, `pathLocale` |
| `@typedintl/core/tabs`                                         | [Locale detection and routing](Locale-Detection-and-Routing#the-locale-in-the-browser): `syncTabs`            |
| `@typedintl/core/syntax/icu`, `.../icu/runtime`, `.../icu/precompiled`, `.../icu/build`, `.../i18next` | [Syntaxes](Syntax-Reference)                                                       |
| `@typedintl/core/providers/react`                              | [React](React-Reference)                                                                                      |
| `@typedintl/core/providers/tanstack-start`                     | [React](React-Reference#tanstack-start): `localeMiddleware`, `localeStep`                                     |
| `@typedintl/core/providers/next`                               | [Next.js](Next.js-Reference): client and server entries                                                          |
| `@typedintl/core/providers/next/proxy`                                         | [Next.js](Next.js-Reference#createproxyi18n-options): `createProxy`                                              |
| `@typedintl/core/errors`                                       | [Errors](Errors-Reference)                                                                                    |
| `@typedintl/core/errors/registry`                              | [Errors](Errors-Reference#the-registry-module): `defineErrors`, `p`, `errorFacts`, `isKnownCode`, without the error client |
| `@typedintl/core/forms`                                        | [Forms](Forms-Reference)                                                                                      |
| `@typedintl/core/testing`                                      | [Testing](Testing): `createTestIntl`, translation and hook mocks, `createErrorClientMock`                                              |
| `@typedintl/cli`                                         | [CLI](CLI-Reference): commands, flags, config schema, rules, exit codes                                       |

### Framework presets

Each preset takes the `defineI18n()` result. These are the canonical imports; there are no aliases.

| Framework      | Import                               | What it adds                                                                                                        |
| -------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Hono           | `@typedintl/core/server/hono`              | `i18nMiddleware(i18n)` (locale per request, locale redirects, `Vary`, `Content-Language`) and `problemHandler(problems)`. |
| Next.js        | `@typedintl/core/providers/next`           | `createNextIntl(i18n, options)`: server and client builds, `Link`, routes, `getErrorClient` / `useErrorClient`.     |
| Next.js proxy  | `@typedintl/core/providers/next/proxy`                     | `createProxy(i18n, { routes })` for `proxy.ts`. A separate entry so the proxy bundle has no React or `next/*` code. |
| TanStack Start | `@typedintl/core/providers/tanstack-start` | `localeMiddleware(i18n)` for `start.ts`, and `localeStep(i18n)` for the same decision between an app's own request steps. |
| React (SPA)    | `@typedintl/core/providers/react`          | `defineI18n` with bound hooks and `useErrorClient`.                                                                 |

## Examples

Runnable apps live in the repository's [`examples/`](https://github.com/Kentakoong/typedintl/tree/main/examples) folder: `nextjs-app-router`, `tanstack-start`, `react-vite` and `node-hono`. The integration guides are generated from them, so every snippet is type-checked. `go-api` serves the same error contract from Go with generated code.
