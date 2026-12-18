`@typedintl/core/split` loads only the namespaces a page renders instead of whole locales. Every namespace module is its own chunk; routes preload the namespaces they render, and the server sends that list with the page so the browser loads the same ones before it hydrates. Keys, params and `useTranslations(namespace)` stay typed by `messages`. Guides: [Organizing translations](Organizing-Translations), [TanStack Start](Integrating-with-TanStack-Start).

Use it when one locale is too large to load whole (thousands of keys across hundreds of files). For a few namespaces, `glob()` with `config.lazy` and `intl.loadNamespace` is enough ([Core](Core-Reference#globmodules-options)).

**Route preloads are the plan; render-time loads are a safety net.** A namespace that no route preloaded still renders correctly: `useTranslations` suspends until it loads, and `t()` reports the miss and loads it. But each one costs a round trip during render (a waterfall in the browser), so treat the development warnings as missing preloads.

## `splitNamespaces(modules, options?)`

A `load` source for `defineI18n`. `modules` is one of:

- a lazy `import.meta.glob` of namespace modules for every locale (the glob's path map lands in the entry chunk), or
- a locale map `{ [locale]: () => import("./locale-catalogs/<locale>") }` of modules whose default export is [`splitCatalog`](#splitcatalogmodules-options) over that locale's lazy glob. Only the loaded locale's small index reaches the browser: the form for large catalogs.

| Option             | Type                                   | Default                                | Meaning                                                                                                                                                                                                 |
| ------------------ | -------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pattern`          | `string \| readonly CatalogPattern[]` | `config.catalogs` when it is a pattern | Splits a glob's module paths into locale and namespace (see `glob()`). Unused for a locale map.                                                                                                        |
| `preloadFallbacks` | `boolean`                              | `false`                                | Load each namespace in the browser with its locale's fallbacks too, as the server always does ([Fallbacks](#fallbacks-load-on-demand-in-the-browser)). Set it for catalogs that are not complete. |
| `localeSwitch` | `"mounted"` or `"loaded"` | `"mounted"` | Selects which namespaces to preload before changing locale. |
| `onRenderLoad` | `(locale, namespace) => void` | Warn once per namespace in development | Runs when a scoped hook must suspend to load a namespace. Throw to fail the render in a test. |

```ts nocheck
import { defineI18n, lazyMessages } from "@typedintl/core";
import { splitNamespaces } from "@typedintl/core/split";
import type * as en from "./locales/en";
import config from "./typedintl.config";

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

Loads the locale's base catalog (with a split source, its index), then each namespace for `locale` (on the server, and for BCP 47 parents in the browser, for every locale of its fallback chain too), and resolves to `forLocale(locale)`. `namespaces` is typed with the paths `useTranslations` takes. Names come from your code, but may come from requests too: only names of 1 to 512 characters count, at most 4096 per call, and a name no module holds loads and keeps nothing. With other sources, `namespaces` is ignored: load lazy namespaces with `intl.loadNamespace`.

```ts nocheck
// a route loader
loader: ({ params }) => i18n.preload(params.locale, { namespaces: ["checkout", "common"] }),
```

By default, `intl.setLocale(next)` preloads the namespaces used by mounted React hooks before switching. An unscoped `useTranslations()` or an app without a React binding that reports mounted scopes falls back to all previously loaded namespaces in the current locale. Choose `localeSwitch: "loaded"` if you also read those namespaces through `intl.t()` outside hooks. Routes should preload the namespaces they need on navigation. When calls overlap, the newest one wins, even if an older one's namespaces load slower.

## Fallbacks load on demand in the browser

The server loads every namespace with its locale's fallbacks (`fallbackLocale`, `defaultLocale`), so it renders their text for keys the locale lacks. The browser loads only the page's locale, plus:

- the fallback namespaces the server says the page used: with each namespace a request records, its [namespace set](#server-rendering-createnamespaceseti18n-and-hydratenamespacesi18n-state) records the fallback's namespace when the locale's modules lack some of its messages;
- a fallback namespace that a `t()` falls through to: it reports `reason: "not-loaded"`, loads it and renders again (the key shows until then, and development warns).

A page with complete literal key coverage can skip the fallback catalog. **Pending patch** — fallback checks will treat `step_one` and `step_other` as independent keys, so a browser can render the same literal lookup as the server on its first pass. On 0.3.0, use `preloadFallbacks: true` when such keys differ. BCP 47 parents (`fr` for `fr-CA`) always load with their locale, since a regional locale overrides only a few keys. For catalogs that are not complete, `splitNamespaces(modules, { preloadFallbacks: true })` loads fallbacks with every namespace in the browser too, so a client-side navigation never shows a key while one loads.

## Server rendering: `createNamespaceSet(i18n)` and `hydrateNamespaces(i18n, state)`

`createNamespaceSet(i18n)` records the namespaces one request preloads and renders. Create one per request (for example in the router context): a set created at module level is shared by every request.

| Member                        | Meaning                                                                                                                                                                                                                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `preload(locale, namespaces)` | `i18n.preload(locale, { namespaces })`, recording the namespaces once they loaded (a failed load records nothing). With a split source, returns `undefined` when the locale and every namespace had loaded already (a warm server, the usual request), else a promise. Without one it always returns a promise. `await` works on both, and a route loader can return it as it is; a router skips its own waiting (TanStack Router's abort race in `beforeLoad`) for a non-promise. |
| `isLoaded(locale, namespaces)` | Since 0.3.0. Checks readiness without loading or recording anything. It checks the locale's own modules, including loads through other sets, hydration and locale switches. It does not wait for on-demand fallbacks. |
| `record(locale, namespace)`   | Records a namespace the request rendered. `<IntlProvider namespaceSet={set}>` calls it for each `useTranslations(namespace)`, loaded or not. A locale that is not supported is skipped.                                                                                                                                                                       |
| `dehydrate()`                 | JSON-safe `{ [locale]: namespaces }` to send with the page: what was preloaded and rendered so far, with the fallback namespaces the page needs ([Fallbacks](#fallbacks-load-on-demand-in-the-browser)). Names no module holds are left out. At most 4096 names a locale are recorded (development warns).                                                         |
| `dehydrateUntil(finished)`    | `{ preloaded, rendered }`: `dehydrate()` now, and a promise of what the set records from now until `finished` settles (only those names; `{}` for none). For frameworks that serialize the page state before rendering, with a serializer that streams promises (TanStack Start's seroval).                                                              |

An unsupported locale is never ready. A name with no matching module needs no load. Without a split source, `isLoaded` tracks successful preloads through this set only. **Pending patch** — a whole-locale base import stays unready while pending or after failure, and another `preload` retries it.

`t()` outside `useTranslations` records nothing: preload its namespace with the route.

`hydrateNamespaces(i18n, state)` loads the dehydrated namespaces in the browser before it hydrates, so the first browser render matches the server's markup. It takes either form: a `dehydrate()` result, or a `dehydrateUntil()` result, whose preloaded namespaces start loading at once and whose rendered ones load as soon as they arrive (it resolves once both loaded; a rendered list that never arrives counts as empty). `state` comes from the page, so it is validated: unknown locales, values that are not lists, names that are not 1 to 512 characters long and anything past 4096 names are skipped, duplicates load once.

By default, a failed import rejects `hydrateNamespaces`. Pass `{ onLoadError(error, { locale, namespaces }) { /* report it */ } }` as the third argument to hydrate with the modules that loaded. The next request for a failed module retries it. Throwing in the handler rejects hydration.

## Preload hints

Since 0.3.0, add `typedintl()` from `@typedintl/cli/vite` to Vite. Once the route loaders finish, return these links in the server-rendered head.

```ts
import type { DehydratedNamespaces } from "@typedintl/core/split";
import { namespacePreloadLinks } from "@typedintl/core/split/chunks";

export function pageHead(namespaces: DehydratedNamespaces) {
  return { links: namespacePreloadLinks(namespaces) };
}
```

Pass `namespaces.dehydrate()` to this function. The helper also accepts the request set directly. It emits one `modulepreload` link per required chunk, including imported chunks and fallbacks, excluding chunks the entry already loads. It cannot predict namespaces first requested during rendering.

Keep `typedintl.config`'s `catalogs` pattern aligned with `splitNamespaces`. For separate builds, build the client first and pass its output directory to the server's plugin, e.g. `typedintl({ clientOutDir: "dist/client" })`. A combined TanStack Start build discovers it automatically. A relative Vite `base` or `experimental.renderBuiltUrl` disables hints with a warning. In development, in the browser and without the plugin, the helper returns an empty array.

## TanStack Start: `setupNamespaceHydration(router, options)`

From `@typedintl/core/providers/tanstack-start`. Start runs the route loaders, then serializes the router state (`dehydrate`), and only then renders the page. A `dehydrate: () => ({ namespaces: set.dehydrate() })` snapshot is taken before any `useTranslations` records its namespace, so a namespace the route tables missed would reach the browser only by loading during hydration (Suspense, or a mismatch for `t()` outside the hook). `setupNamespaceHydration` wraps the router's `dehydrate` and `hydrate` (keeping any you set):

- on the server it sends `set.dehydrateUntil(renderFinished)`: the preloaded namespaces with the first chunk, and the ones recorded during the render as a promise that resolves when the render ends (Start streams it after the page);
- in the browser, `hydrate` waits for `hydrateNamespaces` with that state: the preloaded namespaces load at once, the rendered ones once they arrive.

A page without slow streamed Suspense boundaries pays nothing for the wait: the rest of the page arrives with the HTML. A page that streams hydrates at the end of the stream; when that matters, keep the route preloads complete (the promise then brings `{}`) or send `set.dehydrate()` yourself, so hydration does not wait and namespaces recorded during render load during hydration.

| Option          | Type                                          | Default                                       | Meaning                                                                                                                                     |
| --------------- | --------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `i18n`          | `defineI18n()` result                         | required                                      | The instance.                                                                                                                               |
| `namespaces`    | `NamespaceSet`                                | required                                      | The request's `createNamespaceSet(i18n)`, the one in the router context.                                                                    |
| `onUnpreloaded` | `(namespaces: DehydratedNamespaces) => void` | a console warning in development, else nothing | Called on the server once a page rendered, with the namespaces it used that no route preloaded. Collect them and assert after rendering. The page has already streamed, so a throw cannot fail the request. **Pending patch** — a throw is reported with `reportError` (else `console.error`) on the server, and the browser still receives the namespaces; on 0.3.0 it is an unhandled rejection. |
| `onLoadError` | `(error, { locale, namespaces }) => void` | `reportError` (which monitoring tools catch as an uncaught error), else `console.error` | Reports failed browser imports and lets hydration continue with the loaded modules. Throw to reject hydration. |

```ts nocheck
// src/router.tsx
import { createRouter } from "@tanstack/react-router";
import { setupNamespaceHydration } from "@typedintl/core/providers/tanstack-start";
import { createNamespaceSet } from "@typedintl/core/split";

import { i18n } from "./i18n";
import { routeTree } from "./routeTree.gen";

export function getRouter() {
  const namespaces = createNamespaceSet(i18n);
  const router = createRouter({ routeTree, context: { namespaces } });
  setupNamespaceHydration(router, { i18n, namespaces });
  return router;
}
// a route: loader: ({ params, context }) => context.namespaces.preload(params.locale, ["checkout"])
// the layout: <IntlProvider locale={locale} namespaceSet={context.namespaces}>
```

See [`examples/tanstack-start`](https://github.com/Kentakoong/typedintl/tree/main/examples/tanstack-start).

## Render-time loads

- **`useTranslations(namespace)`** suspends until the namespace has loaded for the rendered locale (React 19 `use`; on React 18 it throws, so preload the namespace before rendering there). Wrap the part of the tree that may wait in `<Suspense>`. A failed load reaches the nearest error boundary; the next render after a second retries it.
- **`t()` of a key whose namespace has not loaded** returns the fallback or the `missing` value, reports `reason: "not-loaded"` with `namespace` through `onMissing` (once per namespace until the instance's state changes: a locale switch or any namespace load), and starts the load; components re-render when it lands. A failing chunk is imported at most once a second. Without `onMissing`, only plain misses are watched, so fallback hits stay allocation-free.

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
| `StreamedNamespaces`      | `dehydrateUntil()` output: `{ preloaded: DehydratedNamespaces; rendered: Promise<DehydratedNamespaces> }`. |
| `SplitCatalog`            | What `splitCatalog` returns.                                      |
