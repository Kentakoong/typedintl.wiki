`@typedintl/core/namespace` makes each namespace a catalog module that loads per locale, so a page loads only the words it renders instead of whole locales. Code imports a namespace by a name with no language (`#locales/checkout`); `useTranslations(checkout)` is typed by that import, and the server sends the namespaces a page used with it, so the browser loads the same ones before it hydrates. Guides: [Organizing translations](Organizing-Translations), [React with Vite](Integrating-with-React-and-Vite), [TanStack Start](Integrating-with-TanStack-Start), [Next.js](Integrating-with-Next.js).

For a small app, a catalog in code is enough: `defineI18n({ messages, load })` with `glob()` and `config.lazy` ([Core](Core-Reference#globmodules-options)).

**Words load before the code that reads them.** With the Vite or Next.js plugin, each `import()` starts the words of the namespaces its module reaches, and a route's `head`, loaders and `beforeLoad` load theirs before they run ([Routes load what they read](#routes-load-what-they-read)). Render-time loads are a safety net: a namespace nothing loaded ahead still renders correctly, since `useTranslations` suspends until it loads, but each one costs a round trip during render, so treat the development warnings as missing loads.

## Namespace modules

1. The main language's file exports `defineMessages({ ... })` from `@typedintl/core`: its words type every `t()` of the namespace.
2. Every other language's file exports plain words, checked with `satisfies TranslationOf<typeof ns>`.
3. Code imports the namespace by a name with no language, through one `imports` entry in `package.json`: `{ "imports": { "#locales/*": "./src/locales/en/*.ts" } }`.

```tsx
// src/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({ title: "Checkout", payment: { title: "Pay by card" } });

// src/locales/de/checkout.ts
import type { TranslationOf } from "@typedintl/core";
import type checkout from "#locales/checkout";

export default {
  title: "Kasse",
  payment: { title: "Mit Karte zahlen" },
} satisfies TranslationOf<typeof checkout>;

// i18n.ts
import { namespaces } from "@typedintl/core/namespace";
import { defineI18n } from "@typedintl/core/providers/react";

export const i18n = defineI18n({ locales: ["en", "de"], load: namespaces() });
export const { IntlProvider, useTranslations } = i18n;

// checkout.tsx
import checkout from "#locales/checkout";
import { useTranslations } from "./i18n";

export function Checkout() {
  const t = useTranslations(checkout); // typed from the import
  const tPayment = useTranslations(checkout, "payment"); // a subtree
  return (
    <section>
      <h1>{t("title")}</h1>
      <h2>{tPayment("title")}</h2>
    </section>
  );
}
```

The import is a handle, not the words: reading `checkout.title` is a type error. Pass it to `useTranslations(ns)`, `t.scope(ns)`, `intl.loadNamespace(ns)` (which resolves to `t` over its words), `getTranslations(ns)` on Next.js, and `i18n.preload(locale, { namespaces: [ns] })`. To load each language on demand, use the CLI's Vite or Next.js plugin, or `node --import @typedintl/cli/register` on Node ([build plugins](CLI-Reference#build-plugins-typedintlclivite-and-typedintlclinext)). Without them, a handle carries only the main language. Catalogs are TypeScript or JavaScript modules; `typedintl migrate --to namespaces` moves an existing app to this layout.

A namespace's id is its path below the locale folder (`locales/en/pages/auth.ts` is `pages.auth`, or `locales/pages/auth/en.ts` with a namespace-first `catalogs` pattern).

## `namespaces(options?)`

The `load` of `defineI18n` for an app whose namespaces are its catalog modules. There is no `messages` option then: each `useTranslations(namespace)` is typed by the namespace it is given. Its own entry point, so an app with a whole catalog does not ship this runtime.

| Option             | Type                          | Default                                | Meaning                                                                                                                                                                                                 |
| ------------------ | ----------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `preloadFallbacks` | `boolean`                     | `false`                                | Load each namespace in the browser with its locale's fallbacks too (`fallbackLocale`, `defaultLocale`), as the server always does ([Fallbacks](#fallbacks-load-on-demand-in-the-browser)). Set it for catalogs that are not complete. |
| `localeSwitch`     | `"mounted"` or `"loaded"`     | `"mounted"`                            | What `setLocale` loads in the new locale before it switches: the namespaces mounted `useTranslations(namespace)` calls read, or every namespace loaded in the current locale. |
| `onRenderLoad`     | `(locale, namespace) => void` | a warning once per namespace in the browser in development | Runs when `useTranslations(namespace)` renders before its namespace loaded and nothing had started loading it, so the render suspends while it loads. Throw to fail that render (in development and tests). |

## Preloading: `i18n.preload(locale, { namespaces })`

Loads each namespace for `locale` (on the server, and for BCP 47 parents in the browser, for every locale of its fallback chain too), and resolves to `forLocale(locale)`. `namespaces` takes namespace imports. A string name counts only at 1 to 512 characters, at most 4096 per call, and a name no module holds loads nothing. The locale has no catalog of its own here, so `preload(locale)` without `namespaces` loads nothing, and development warns.

```ts nocheck
// a route loader that reads words outside React, where no plugin loads them
loader: ({ params }) => i18n.preload(params.locale, { namespaces: [checkout, common] }),
```

By default, `intl.setLocale(next)` loads the namespaces mounted `useTranslations(namespace)` calls read before switching, so mounted components do not suspend. An unscoped `useTranslations()`, or an app without a React binding that reports mounted namespaces, falls back to every namespace loaded in the current locale. Choose `localeSwitch: "loaded"` if you also read namespaces through `intl.t()` outside hooks. When calls overlap, the newest one wins, even if an older one's namespaces load slower.

## Routes load what they read

A route's code outside components reads words synchronously: a TanStack Router or Start route's `head`, `loader` and `beforeLoad`, or a React Router route module's `loader`, `action` and `meta`. The Vite plugin follows that code's imports at build time (not its components', which `useTranslations` waits for) and loads the namespaces it reaches before the code runs, in the route's locale. From a helper module, only the exports the route imports count; a module that cannot be read by name (a namespace import, a side-effect import, an `import()`) counts whole. With a `createNamespaceSet` in the router context, the page also sends them. Under Vitest, each route module loads its namespaces in every locale as it is imported, so a test can call `head()` or `meta()` directly. `TYPEDINTL_DEBUG_ROUTES=1` logs each route's reads.

Existing `preload` calls keep working, and loading twice costs nothing. Keep explicit loads for code the plugin cannot follow: a module the route never imports, a server handler, a script (`await intl.loadNamespace(checkout)` or `i18n.preload`). On Next.js, `await getTranslations(checkout)` waits for its words.

## Fallbacks load on demand in the browser

The server loads every namespace with its locale's fallbacks (`fallbackLocale`, `defaultLocale`), so it renders their text for keys the locale lacks. The browser loads only the page's locale, plus:

- the fallback namespaces the server says the page used: with each namespace a request records, its [namespace set](#server-rendering-createnamespaceseti18n-and-hydratenamespacesi18n-state) records the fallback's namespace when the locale's module lacks some of its messages;
- a fallback namespace that a `t()` falls through to: it reports `reason: "not-loaded"`, loads it and renders again (the key shows until then, and development warns);
- on a locale switch, the fallbacks the new locale's words need, so its first render shows no key.

Catalogs checked complete (`satisfies TranslationOf<typeof ns>`, `typedintl check`) then never download the fallback. BCP 47 parents (`fr` for `fr-CA`) always load with their locale, since a regional locale overrides only a few keys. For catalogs that are not complete, `namespaces({ preloadFallbacks: true })` loads fallbacks with every namespace in the browser too, so a client-side navigation never shows a key while one loads.

## Server rendering: `createNamespaceSet(i18n)` and `hydrateNamespaces(i18n, state)`

`createNamespaceSet(i18n)` records the namespaces one request preloads and renders. Create one per request (for example in the router context): a set created at module level is shared by every request.

| Member                        | Meaning                                                                                                                                                                                                                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `preload(locale, namespaces)` | Loads namespace imports in `locale` and records them. Returns `undefined` when every one had loaded already (a warm server, the usual request), else a promise that resolves once they have. `await` works on both, and a route loader can return it as it is; a router skips its own waiting (TanStack Router's abort race in `beforeLoad`) for a non-promise. |
| `isLoaded(locale, namespaces)` | `true` when a `preload` of them would load nothing, whoever loaded them. Starts no load and records nothing. |
| `record(locale, namespace)`   | Records a namespace the request rendered. `<IntlProvider namespaceSet={set}>` calls it for each `useTranslations(namespace)`, loaded or not. A locale that is not supported is skipped.                                                                                                                                                                       |
| `dehydrate()`                 | JSON-safe `{ [locale]: ids }` to send with the page: what was preloaded and rendered so far (the page's locale first), with the fallback namespaces the page needs ([Fallbacks](#fallbacks-load-on-demand-in-the-browser)). Names no module holds are left out. At most 4096 names a locale are recorded (development warns).                                                         |
| `dehydrateUntil(finished)`    | `{ preloaded, rendered }`: `dehydrate()` now, and a promise of what the set records from now until `finished` settles. For frameworks that serialize the page state before rendering, with a serializer that streams promises (TanStack Start's seroval).                                                              |

`t()` outside `useTranslations` records nothing: load its namespace with the route.

`hydrateNamespaces(i18n, state, options?)` loads the dehydrated namespaces in the browser before it hydrates, so the first browser render matches the server's markup. It takes either form: a `dehydrate()` result, or a `dehydrateUntil()` result, whose preloaded namespaces start loading at once and whose rendered ones load as soon as they arrive (it resolves once both loaded; a rendered list that never arrives counts as empty). `state` comes from the page, so it is validated: unknown locales, values that are not lists, names that are not 1 to 512 characters long and anything past 4096 names are skipped, duplicates load once.

By default, a failed load rejects `hydrateNamespaces`. Pass `{ onLoadError(error, { locale, namespaces }) { /* report it */ } }` as the third argument to hydrate with what loaded. A namespace that failed loads again when a component asks for it. Throwing in the handler rejects hydration.

## Preload hints

With `typedintl()` from `@typedintl/cli/vite`, the server build knows which files of the client build hold each namespace's words. `namespacePreloadLinks(namespaces, options?)` from `@typedintl/core/namespace/chunks` returns the `<link>` hints for them, for the server to render in the page's `<head>`, so the browser requests them with the page instead of after the entry script ran. A words file is `{ rel: "preload", as: "fetch", crossOrigin: "anonymous", href }` (the form a `fetch()` of the same URL reuses), a chunk `{ rel: "modulepreload", href }`.

```ts
import type { NamespaceSet } from "@typedintl/core/namespace";
import { namespacePreloadLinks } from "@typedintl/core/namespace/chunks";

export function pageHead(namespaces: NamespaceSet, code: readonly string[], locale: string) {
  return { links: namespacePreloadLinks(namespaces, { code, locale }) };
}
```

`namespaces` is the request's set (or its `dehydrate()` output). `options.code` lists the code chunks the page preloads (a route's chunks: `routeChunks(router)` on TanStack Start), whose namespaces are hinted too in `options.locale`, so a first request whose render has not recorded them yet still hints them; `options.routes` takes matched route ids instead, read from the router the set was set up with. It emits one link per file, without duplicates, excluding what the entry already loads. In development, in the browser and without the plugin, it returns an empty array. `namespacePreloadLinks(chunks, namespaces, options?)` from `@typedintl/core/namespace` does the same with a chunk map of your own (`{ ...namespaceChunks, base: "https://cdn.example/" }`).

Keep `typedintl.config`'s `catalogs` pattern aligned with the namespace modules. For separate builds, build the client first and pass its output directory to the server's plugin, e.g. `typedintl({ clientOutDir: "dist/client" })`. A combined build (TanStack Start, any app build of both environments) finds it by itself. With a relative Vite `base`, or an `experimental.renderBuiltUrl` that decides URLs at run time, files are hinted under the URL of the page's own `code` chunks. A server build that read the client build fails when a file it reads or hints is missing from the client's output folder.

## Server words: `readWordsWith(reader)`

The client build writes the words of the namespaces the same pages use into one JSON file per locale, which the browser fetches. A server build can read those files instead of holding the words as code (`serverWords` of the Vite plugin):

- `"auto"` (default): a build for Cloudflare Workers whose Wrangler config names a static assets binding (or has no Wrangler config: `ASSETS`) holds no words and reads each file from that binding once per isolate, with nothing to write in the Worker. Every other server (Node) keeps its words as code.
- `"bundled"`: the words are in the server's code.
- `"client"`: the server holds no words and reads the client build's files through the reader it is given. Call `readWordsWith(reader)` once where the server starts, before a request renders.

```ts
import { readWordsWith, wordsFromDirectory } from "@typedintl/core/namespace";

// A Node server next to the client build
readWordsWith(wordsFromDirectory(new URL("../client/", import.meta.url)));
```

`wordsFromDirectory(directory)` reads the files from disk (Node.js 22.3 or newer, Deno, Bun); `wordsFromAssets(assets, origin?)` reads them through a static assets binding (`env.ASSETS`) or any `fetch`-like function in front of where they are deployed. A reader the app sets always wins over a Worker's own binding. Each file is read once for the life of the process.

## Words outside the runtime

| Export                         | From                            | Meaning |
| ------------------------------ | ------------------------------- | ------- |
| `loadWithWords(() => import("./chart"))` | `@typedintl/core/namespace` | Resolves to the module once the words of the namespaces it reaches loaded too, for code that reads them outside React right after (a route loader, a store, a command). In the browser only, in the page's locale (under Vitest, in the active one until a locale is chosen); on a server, or without the plugin, it is the `import()` alone. The plugin's `loaderFunctions` option gives the same wait to `import()` calls passed to named loader functions (`React.lazy`). |
| `defaultWords(ns)`             | `@typedintl/core`               | The main language's words as plain, deeply frozen data, synchronously ([Core](Core-Reference#namespaces-definemessages-and-defaultwords)). Throws when they are not in memory: preload the default locale first. |
| `defineMessages(words, { bundled: true })` | `@typedintl/core`   | A namespace whose words in every locale are part of the code that imports it: it never loads, so it renders when nothing can (an error page outside the provider, a chunk that failed). Every importer ships every language. |
| `bundledWords(ns)`             | `@typedintl/core/namespace`     | The words of a bundled namespace in every locale, `{ [locale]: words }`, synchronously and with no instance, so it works at the top of a module and in a `missing` callback. A locale without its own file has its parents' words, then the main language's. Needs the plugin (or `--import @typedintl/cli/register`); throws without it. |

```ts
// src/locales/en/fatal.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({ title: "Something went wrong" }, { bundled: true });

// chart.ts
export function drawChart(): void {}

// fatal-page.ts
import { bundledWords, loadWithWords } from "@typedintl/core/namespace";
import fatal from "#locales/fatal";

// No instance, no load: every locale's words are in this bundle.
const copy = bundledWords(fatal);
export const fatalTitle = (locale: keyof typeof copy): string => copy[locale].title;

// The chart module, once the words of the namespaces it reaches loaded too.
export async function openChart(): Promise<void> {
  const { drawChart } = await loadWithWords(() => import("./chart.ts"));
  drawChart();
}
```

## TanStack Start: `setupNamespaceHydration(router, options)`

From `@typedintl/core/providers/tanstack-start`. Start runs the route loaders, then serializes the router state (`dehydrate`), and only then renders the page. A `dehydrate: () => ({ namespaces: set.dehydrate() })` snapshot is taken before any `useTranslations` records its namespace, so a namespace no route loaded would reach the browser only by loading during hydration (Suspense, or a mismatch for `t()` outside the hook). `setupNamespaceHydration` wraps the router's `dehydrate` and `hydrate` (keeping any you set):

- on the server it sends `set.dehydrateUntil(renderFinished)`: the preloaded namespaces with the first chunk, and the ones recorded during the render as a promise that resolves when the render ends (Start streams it after the page);
- in the browser, `hydrate` waits for `hydrateNamespaces` with that state: the preloaded namespaces load at once, the rendered ones once they arrive.

A page without slow streamed Suspense boundaries pays nothing for the wait: the rest of the page arrives with the HTML. A page that streams hydrates at the end of the stream.

| Option          | Type                                          | Default                                       | Meaning                                                                                                                                     |
| --------------- | --------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `i18n`          | `defineI18n()` result                         | required                                      | The instance.                                                                                                                               |
| `namespaces`    | `NamespaceSet`                                | required                                      | The request's `createNamespaceSet(i18n)`, the one in the router context.                                                                    |
| `locale`        | `boolean \| () => string \| undefined`        | `false`                                       | Send the request's locale with the page, and switch `i18n.intl` to it in the browser before hydrating, so code outside components (a toast, a loader, `localeFunctionMiddleware`) uses it from the start. `true` sends the locale `localeMiddleware` detected; a function returns the one to send. A locale the app does not support is not sent; a failed switch is reported and does not stop hydrating. |
| `onUnpreloaded` | `(namespaces: DehydratedNamespaces) => void` | nothing                                       | Called on the server once a page rendered, with the namespaces it recorded that no route preloaded. Collect them in tests to assert what a page renders. The page has already streamed, so a throw cannot fail the request: it is reported with `reportError` (else `console.error`), and the browser still receives the namespaces. |
| `onLoadError` | `(error, { locale, namespaces }) => void` | `reportError` (which monitoring tools catch as an uncaught error), else `console.error` | Reports failed browser loads and lets hydration continue with what loaded. Throw to stop hydrating. |

```ts nocheck
// src/router.tsx
import { createRouter } from "@tanstack/react-router";
import { createNamespaceSet } from "@typedintl/core/namespace";
import { setupNamespaceHydration } from "@typedintl/core/providers/tanstack-start";

import { i18n } from "./i18n";
import { routeTree } from "./routeTree.gen";

export function getRouter() {
  const namespaces = createNamespaceSet(i18n);
  const router = createRouter({ routeTree, context: { namespaces } });
  setupNamespaceHydration(router, { i18n, namespaces, locale: true });
  return router;
}
// the layout: <IntlProvider locale={locale} namespaceSet={context.namespaces}>
```

`routeChunks(router)` from the same entry gives the chunks Start preloads for the matched routes, for [preload hints](#preload-hints). See [`examples/tanstack-start`](https://github.com/Kentakoong/typedintl/tree/main/examples/tanstack-start) and the [TanStack Start guide](Integrating-with-TanStack-Start).

## Render-time loads

- **`useTranslations(namespace)`** suspends until the namespace has loaded for the rendered locale (React 19 `use`; on React 18 it throws, so load the namespace before rendering there). Wrap the part of the tree that may wait in `<Suspense>`. A failed load reaches the nearest error boundary; the next render after a second retries it.
- **`t()` of a key whose namespace has not loaded** (`t.scope(checkout)` before its words arrived) returns the fallback or the `missing` value, reports `reason: "not-loaded"` with `namespace` through `onMissing` (once per namespace until the instance's state changes: a locale switch or any namespace load), and starts the load; components re-render when it lands. A failing chunk is imported at most once a second.

## `MissingTranslationEvent` with namespaces

| Field       | Type                  | Meaning                                                                                  |
| ----------- | --------------------- | ---------------------------------------------------------------------------------------- |
| `reason`    | `"not-loaded"`        | The key's namespace had not loaded yet; its load has started.                            |
| `namespace` | `string \| undefined` | The namespace that had not loaded (only with `reason: "not-loaded"`).                    |

## Types

| Type                         | Meaning                                                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Namespace<TWords>`, `BundledNamespace<TWords>`, `WordsOf<typeof ns>` | A namespace import, one whose words ship in every locale, and its main-language words (also from `@typedintl/core`). |
| `NamespaceRuntimeOptions`    | The options of `namespaces()`.                                                                            |
| `NamespaceSet<TLocale>`, `NamespaceSetI18n` | What `createNamespaceSet` returns, and what it reads of a `defineI18n()` result.            |
| `DehydratedNamespaces`       | `dehydrate()` output: `Readonly<Record<string, readonly string[]>>`.                                      |
| `StreamedNamespaces`         | `dehydrateUntil()` output: `{ preloaded: DehydratedNamespaces; rendered: Promise<DehydratedNamespaces> }`. |
| `HydrateNamespacesOptions`, `NamespaceLoadFailure`, `NamespacePreloader` | `hydrateNamespaces`' options, the failure its `onLoadError` gets, and what it reads of the instance. |
| `NamespaceChunks`, `NamespacePreloadLink`, `NamespacePreloadOptions` | The chunk map, one hint, and `namespacePreloadLinks`' options.                              |
| `WordsReader`, `WordsAssets`, `WordsResponse` | A words-file reader, and what `wordsFromAssets` uses of an assets binding and its response. |
