Choose a library based on the messages you write, the build steps you can run and the integrations you need. The [benchmark report](https://github.com/Kentakoong/typedintl/blob/main/benchmarks/README.md) gives the measurements, versions, date and machine for one run. The [FAQ](FAQ#comparisons) covers the API differences.

## At a glance

|                                       | typedintl (simple)    | typedintl (ICU)                   | i18next                     | @formatjs/intl         | use-intl          | Lingui                 | Paraglide JS            | typesafe-i18n                         |
| ------------------------------------- | --------------------- | --------------------------------- | --------------------------- | ---------------------- | ----------------- | ---------------------- | ----------------------- | ------------------------------------- |
| Typed keys                            | yes                   | yes                               | yes (augmentation)          | ids (augmentation)     | yes               | no                     | yes (generated)         | yes                                   |
| Typed params                          | yes                   | yes, with ICU argument types      | yes                         | no                     | yes               | no                     | yes (generated)         | top-level keys only                   |
| Types without a build or codegen step | yes                   | yes                               | yes                         | yes                    | yes               | n/a                    | no (compiler output)    | partly¹                               |
| Message syntax                        | `{name}`, `<b>tags</b>` | ICU MessageFormat               | `{{name}}`, suffix plurals  | ICU                    | ICU               | ICU, compiled          | inlang message format   | own syntax                            |
| Rich text in the core                 | yes                   | yes                               | no²                         | yes                    | yes               | no²                    | as parts                | no                                    |

1. typesafe-i18n types params through its generator. The generator needs the TypeScript JS API, which TypeScript 7 does not ship, so the benchmark uses `typesafeI18nObject`, which types params of top-level keys only.
2. i18next and Lingui render rich text in their React components (`<Trans>`), not in the core.

## Reading the measurements

The harness checks each scenario's output before timing it. Compare plural and interpolation for translated UI, cold start for short-lived processes and the full bundle for apps shipping multiple locales. The minimal runtime and a bundle containing 200 messages in two languages answer different questions.

For typed catalogs, look at both the rejected calls and the extra compiler time for 2,000 keys. A missing result means that the harness did not measure that configuration. Reproduce the report with `pnpm bench:compare` at the repository root.

## Which one should I pick?

- **typedintl** if you want compile-time-checked keys and params with no build step, fast formatting of real messages (plurals, selects, rich text), and a small runtime. The core also covers error contracts, routing and SEO. Install `@typedintl/cli` separately for catalog checks, migration and error-contract code for Go and Python.
- **Paraglide JS** if you prefer generated functions for lookups and a compile step is fine.
- **typesafe-i18n** if bundle size and type-check time are the priority and your catalogs are flat (or you are on TypeScript 6 and can run its generator).
- **i18next** if you depend on its plugin ecosystem. typedintl reads i18next-style messages through `@typedintl/core/syntax/i18next`, and `typedintl migrate` converts them.
- **next-intl** if you want a Next.js-only library with its conventions. typedintl's API names are close (`useTranslations`, `getTranslations`), and it also works outside Next.js.
- **react-intl or Lingui** if you prefer messages written inline in components and extracted at build time. typedintl keeps the catalog as the source of truth.
