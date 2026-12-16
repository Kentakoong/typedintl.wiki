`@typedintl/core/split` loads only the namespaces a page renders instead of whole locales. Every namespace module is its own chunk; routes preload the namespaces they render, and the server sends that list with the page so the browser loads the same ones before it hydrates. Keys, params and `useTranslations(namespace)` stay typed by `messages`. Guides: [Organizing translations](Organizing-Translations), [TanStack Start](Integrating-with-TanStack-Start).

Use it when one locale is too large to load whole (thousands of keys across hundreds of files). For a few namespaces, `glob()` with `config.lazy` and `intl.loadNamespace` is enough ([Core](Core-Reference#globmodules-options)).

**Route preloads are the plan; render-time loads are a safety net.** A namespace that no route preloaded still renders correctly: `useTranslations` suspends until it loads, and `t()` reports the miss and loads it. But each one costs a round trip during render (a waterfall in the browser), so treat the development warnings as missing preloads.

## `splitNamespaces(modules, options?)`

A `load` source for `defineI18n`. `modules` is one of:

- a lazy `import.meta.glob` of namespace modules for every locale (the glob's path map lands in the entry chunk), or
- a locale map `{ [locale]: () => import("./locale-catalogs/<locale>") }` of modules whose default export is [`splitCatalog`](#splitcatalogmodules-options) over that locale's lazy glob. Only the loaded locale's small index reaches the browser: the form for large catalogs.

| Option    | Type                                   | Default                                              | Meaning                                                            |
| --------- | -------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------ |
| `pattern` | `string \| readonly CatalogPattern[]` | `config.catalogs` when it is a pattern               | Splits a glob's module paths into locale and namespace (see `glob()`). Unused for a locale map. |

```ts
import { defineI18n, lazyMessages } from "@typedintl/core";
import { splitNamespaces } from "@typedintl/core/split";
import type en from "./locales/en";

export const i18n = defineI18n({
  config,
  messages: lazyMessages<typeof en>(),
  load: splitNamespaces({
    en: () => import("./locale-catalogs/en"),
    th: () => import("./locale-catalogs/th"),
  }),
});
```

Dotted namespaces nest (`locales/pages/auth/th.ts` is `pages.auth`). A module may sit above another (`pages` and `pages.home`): loading `pages.home` takes only the `home` subtree of the `pages` module, and loading `pages` loads both.

`createNextIntl` does not read split namespaces yet.

## `splitCatalog(modules, options?)`

One locale's catalog from a lazy glob of its namespace modules: the split counterpart of `catalogFromGlob` (which takes an eager glob and bundles the whole locale). Export it as the default export of the locale's module.

| Option    | Type                                   | Meaning                                          |
| --------- | -------------------------------------- | ------------------------------------------------ |
| `pattern` | `string \| readonly CatalogPattern[]` | Splits paths into locale and namespace.          |
| `locale`  | `string`                               | The locale to keep.                              |

```ts
// locale-catalogs/th.ts
import { splitCatalog } from "@typedintl/core/split";

export default splitCatalog(import.meta.glob(["../locales/**/th.ts", "!../locales/**/index.ts"]), {
  pattern: "locales/{namespace}/{locale}.ts",
  locale: "th",
});
```

## Preloading: `i18n.preload(locale, { namespaces })`

Loads the locale's base catalog (with a split source, its index), then each namespace for `locale` and every locale of its fallback chain, and resolves to `forLocale(locale)`. `namespaces` is typed with the paths `useTranslations` takes. Names come from your code, but may come from requests too: only names of 1 to 512 characters count, at most 4096 per call, and a name no module holds loads and keeps nothing. With other sources, `namespaces` is ignored: load lazy namespaces with `intl.loadNamespace`.

```ts
// a route loader
loader: ({ params }) => i18n.preload(params.locale, { namespaces: ["checkout", "common"] }),
```

`intl.setLocale(next)` first loads, in `next`, the namespaces already loaded for the current locale, then switches: mounted components re-render in the new locale without suspending.

## Server rendering: `createNamespaceSet(i18n)` and `hydrateNamespaces(i18n, state)`

`createNamespaceSet(i18n)` records the namespaces one request preloads. Create one per request (for example in the router context): a set created at module level is shared by every request.

| Member                           | Meaning                                                                                                                                                                                                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `preload(locale, namespaces)`    | `i18n.preload(locale, { namespaces })`, recording the namespaces once they loaded (a failed load records nothing). When the locale and every namespace already loaded (a warm server), it returns at once without a promise of its own.                     |
| `dehydrate()`                    | JSON-safe `{ [locale]: namespaces }` to send with the page: the recorded namespaces, plus any namespace the server instance loaded during render for those locales (it renders with them from then on, so the browser must load them too). Development warns about the latter on every request. At most 4096 names are recorded (development warns). |

`hydrateNamespaces(i18n, state)` loads the dehydrated namespaces in the browser before it hydrates, so the first browser render matches the server's markup. `state` comes from the page, so it is validated: unknown locales, values that are not lists, names that are not 1 to 512 characters long and anything past 4096 names are skipped, duplicates load once.

```ts
// router.tsx (TanStack Start)
import { createNamespaceSet, hydrateNamespaces } from "@typedintl/core/split";

export function getRouter() {
  const namespaces = createNamespaceSet(i18n);
  return createRouter({
    routeTree,
    context: { namespaces },
    dehydrate: () => ({ namespaces: namespaces.dehydrate() }),
    hydrate: (state) => hydrateNamespaces(i18n, state.namespaces),
  });
}
// a route: loader: ({ params, context }) => context.namespaces.preload(params.locale, ["checkout"])
```

See [`examples/tanstack-start`](https://github.com/Kentakoong/typedintl/tree/main/examples/tanstack-start).

## Render-time loads

- **`useTranslations(namespace)`** suspends until the namespace has loaded for the rendered locale (React 19 `use`). Wrap the part of the tree that may wait in `<Suspense>`. A failed load reaches the nearest error boundary; the next render after a second retries it.
- **`t()` of a key whose namespace has not loaded** returns the fallback or the `missing` value, reports `reason: "not-loaded"` with `namespace` through `onMissing` (once per namespace until the instance changes), and starts the load; components re-render when it lands. A failing chunk is imported at most once a second. Without `onMissing`, only plain misses are watched, so fallback hits stay allocation-free.

## `MissingTranslationEvent` with split namespaces

| Field       | Type                  | Meaning                                                                                  |
| ----------- | --------------------- | ---------------------------------------------------------------------------------------- |
| `reason`    | `"not-loaded"`        | The key's split namespace had not loaded yet; its load has started.                      |
| `namespace` | `string \| undefined` | The namespace that had not loaded (only with `reason: "not-loaded"`).                    |

## Types

| Type                      | Meaning                                                           |
| ------------------------- | ----------------------------------------------------------------- |
| `NamespaceOf<typeof i18n>` | The namespaces of a `defineI18n()` result (`useTranslations` scopes). |
| `NamespaceSet<typeof i18n>` | What `createNamespaceSet` returns.                               |
| `DehydratedNamespaces`    | `dehydrate()` output: `Readonly<Record<string, readonly string[]>>`. |
| `SplitCatalog`            | What `splitCatalog` returns.                                      |
