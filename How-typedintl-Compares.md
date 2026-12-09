How typedintl compares with i18next, @formatjs/intl (react-intl), use-intl (next-intl), Lingui, Paraglide JS and typesafe-i18n: what it does better, and where another library is the better pick.

Everything below comes from the [benchmark harness](https://github.com/Kentakoong/typedintl/blob/main/benchmarks/README.md), so it is checked rather than claimed:

- A scenario counts as supported only when the library produces exactly the expected string. "n/a" means it has no such feature.
- A library counts as typing keys or params only when its type-check project rejects an unknown key or a missing param.
- The numbers are from one Bench workflow run on a GitHub-hosted runner (2 vCPU, Node 24) with the versions pinned in `benchmarks/package.json`. Absolute numbers vary by machine, so compare the ratios.

The [FAQ](FAQ#comparisons) covers the design differences in prose.

## At a glance

Speed is calls per second for one message (higher is better). Size, memory and type-checking cost are lower-is-better. **Bold** marks the best of these libraries in each row.

|                                       | typedintl (simple)    | typedintl (ICU)                   | i18next                     | @formatjs/intl         | use-intl          | Lingui                 | Paraglide JS            | typesafe-i18n                         |
| ------------------------------------- | --------------------- | --------------------------------- | --------------------------- | ---------------------- | ----------------- | ---------------------- | ----------------------- | ------------------------------------- |
| Typed keys                            | yes                   | yes                               | yes (augmentation)          | ids (augmentation)     | yes               | no                     | yes (generated)         | yes                                   |
| Typed params                          | yes                   | yes, with ICU argument types      | yes                         | no                     | yes               | no                     | yes (generated)         | top-level keys only                   |
| Types without a build or codegen step | yes                   | yes                               | yes                         | yes                    | yes               | n/a                    | no (compiler output)    | partly¹                               |
| Message syntax                        | `{name}`, `<b>tags</b>` | ICU MessageFormat               | `{{name}}`, suffix plurals  | ICU                    | ICU               | ICU, compiled          | inlang message format   | own syntax                            |
| Rich text in the core                 | yes                   | yes                               | no²                         | yes                    | yes               | no²                    | as parts                | no                                    |
| Plural                                | 4.6M                  | **5.2M**                          | 0.28M                       | 0.10M                  | 0.14M             | 0.29M                  | 1.0M                    | 1.7M                                  |
| Select                                | 8.4M                  | 8.7M                              | 0.62M                       | 0.13M                  | 0.20M             | 2.4M                   | **42M**                 | 0.70M                                 |
| Interpolation (2 params)              | 4.4M                  | 6.4M                              | 0.41M                       | 0.14M                  | 0.20M             | 4.5M                   | **18M**                 | 4.7M                                  |
| Rich text                             | 2.0M                  | 6.7M                              | n/a                         | 0.13M                  | 0.20M             | n/a                    | **12M**                 | n/a                                   |
| Number + date in a message            | 0.54M                 | **0.65M**                         | 0.10M                       | 0.09M                  | 0.12M             | 0.34M                  | 0.02M                   | 0.54M                                 |
| Switch locale + lookup                | **7.7M**              | 6.8M                              | 0.19M                       | 0.05M                  | 0.50M             | 1.6M                   | 6.1M                    | 0.11M                                 |
| Cold start (create + first format)    | 0.63M                 | 0.24M                             | 0.05M                       | 0.05M                  | 0.07M             | 0.93M                  | **9.8M**                | 0.02M                                 |
| Runtime size (gzip)                   | 3.4 kB                | 14.0 kB (6.5 kB precompiled)      | 16.6 kB                     | 13.4 kB (6.1 kB precompiled) | 14.8 kB     | 2.6 kB                 | 4.6 kB                  | **1.3 kB**                            |
| Memory after formatting 10,000 messages | **2.4 MiB**         | 7.6 MiB                           | 2.9 MiB                     | 39.3 MiB               | 19.8 MiB          | 4.0 MiB                | 33.4 MiB                | 4.2 MiB                               |
| Extra `tsc` time, 2,000 typed keys    | 355 ms (342 ms with `messagesOf`) | 559 ms                | 1,452 ms                    | 493 ms (ids only)      | 974 ms            | n/a                    | 399 ms                  | **170 ms**¹                           |

1. typesafe-i18n types params through its generator. The generator needs the TypeScript JS API, which TypeScript 7 does not ship, so the benchmark uses `typesafeI18nObject`, which types params of top-level keys only.
2. i18next and Lingui render rich text in their React components (`<Trans>`), not in the core.

## Where typedintl is better

- **Messages with arguments are fast without a compiler.** Plural, select, interpolation, number/date and rich text format 3–67× faster than in i18next, @formatjs/intl and use-intl, the other libraries that interpret messages at runtime. Plural is the fastest of all eight libraries: 3× typesafe-i18n and 5× Paraglide.
- **Types with no build step.** Keys, `{param}` names, ICU argument types and rich-text tags are inferred from an `as const` catalog. No generator or augmentation is needed. The same 2,000-key catalog type-checks 2.7–4.1× faster than in use-intl and i18next with the simple syntax, and 1.7–2.6× faster with ICU. Both of those libraries type keys and params to a similar depth.
- **The fastest locale switch,** and among the smallest memory footprints: 2.4 MiB for 10,000 messages with the simple syntax. Paraglide holds 33 MiB of generated functions for the same catalog.
- **Choose your trade-off per app.** The simple syntax (3.4 kB) needs no parser. ICU comes either with the runtime parser or precompiled by the Vite and Next.js plugins (6.5 kB), and both give the same API and types. `messagesOf(t)` gives typesafe-i18n-style `m.section.key(params)` calls at a lower type cost.
- **More of the i18n stack in one package:**
  - a typed error contract (RFC 9457) shared by server and client, with Go and Python code generation ([Error contract](Error-Contract));
  - locale detection that never crosses scripts, with `Vary` handling ([Locale detection and routing](Locale-Detection-and-Routing));
  - typed localized routes, `hreflang` and sitemaps ([SEO](SEO-Reference));
  - form error mapping ([Forms](Integrating-with-Forms));
  - a CLI that finds missing, unused and hardcoded text in CI, with SARIF output ([CLI](CLI-Reference)), and migrates from i18next and next-intl ([Migrating](Migrating-to-typedintl)).

## Where another library is better

- **Paraglide JS** compiles each message into a function. That makes it faster on plain lookups and on simple interpolation, select and rich text (1.8–5×), and 15–40× faster at cold start. The cost is 14× more memory for a large catalog, and a slower plural and number/date: it creates a new `Intl.DateTimeFormat` on every call when a message has no `timeZone`.
- **typesafe-i18n** is smaller (1.3 kB against 3.4 kB gzip) and about 2× cheaper to type-check. Its interpolation is 9% faster than the simple syntax's, though ICU is 35% faster than typesafe-i18n's. typedintl is 3× faster on plural, 12× on select, 30× at cold start and 70× on a locale switch.
- **@formatjs/intl with `formatjs compile --ast`** returns plain strings without arguments 2.3× faster. Every message with arguments is 7–67× slower than in typedintl (30× or more for everything except number/date).
- **Lingui** is smaller (2.6 kB) and creates instances faster (cold start 0.93M against 0.63M). It types neither keys nor params, and leaves rich text to its React component.
- **rosetta** (in the benchmark tables as a baseline) is the smallest at 0.85 kB. It has no types, no plural rules and no fallback locale.

## Which one should I pick?

- **typedintl** if you want compile-time-checked keys and params with no build step, fast formatting of real messages (plurals, selects, rich text), and a small runtime. Also if you want the error contract, routing, SEO and the CLI in the same package.
- **Paraglide JS** if the fastest possible lookups and cold start matter more than memory, and a compile step is fine.
- **typesafe-i18n** if bundle size and type-check time are the priority and your catalogs are flat (or you are on TypeScript 6 and can run its generator).
- **i18next** if you depend on its plugin ecosystem. typedintl reads i18next-style messages through `@typedintl/core/syntax/i18next`, and `typedintl migrate` converts them.
- **next-intl** if you want a Next.js-only library with its conventions. typedintl's API names are close (`useTranslations`, `getTranslations`), and it also works outside Next.js.
- **react-intl or Lingui** if you prefer messages written inline in components and extracted at build time. typedintl keeps the catalog as the source of truth.
