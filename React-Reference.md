React bindings: a provider, hooks and a component over a `createIntl` instance. Works with React 18 and 19 and in any React framework; for its gzip size see the [README's size table](https://github.com/Kentakoong/typedintl/blob/main/README.md#subpath-exports). `react` is an optional peer dependency. Guides: [React](Integrating-with-React), [React with Vite](Integrating-with-React-and-Vite).

```tsx
import {
  IntlProvider,
  useTranslations,
  useLocale,
  useOnLocaleChange,
  useNow,
  T,
  createReactIntl,
} from "@typedintl/core/providers/react";
```

The unbound exports are typed through [`Register`](Core-Reference#types): register your instance once and every hook and `T` is typed with your catalog. `createReactIntl(intl)` is the alternative that binds the same exports to one instance without module augmentation.

## `<IntlProvider>`

```typescript
function IntlProvider(props: IntlProviderProps): ReactNode;
```

| Prop       | Type             | Default                               | Description                                                                                                                                                                                                                                                                                                               |
| ---------- | ---------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `intl`     | `IntlInstance`   | required                              | The instance whose translations and locale descendants use.                                                                                                                                                                                                                                                               |
| `locale`   | `TLocale`        | `intl.getLocale()`                    | Controlled locale. When it differs from the instance's, the subtree renders in it from the first render (also on the server and during hydration) and the provider calls `intl.setLocale(locale)` after mount. Load failures are reported, never thrown. A lazily loaded catalog must be loaded before the server render. A render in another locale starts that locale's loads at once (with namespaces); it waits only for namespaces whose words are still missing, so a switch to words already loaded neither suspends nor shows the earlier locale's text. |
| `now`      | `Date \| number` | none (`useNow()` uses the mount time) | Fixed "current time" returned by `useNow()` (without `updateInterval`). Pass the server's request time to keep relative dates hydration-safe.                                                                                                                                                                             |
| `timeZone` | `string`         | the instance's `timeZone`             | IANA time zone (`"Europe/Berlin"`, `"UTC"`) of dates formatted in messages (ICU `{d, date}` and `{t, time}`, i18next `datetime`) in this subtree, over the instance's own. Pass the same zone on the server and in the browser so dates hydrate without a mismatch. A named ICU style with its own `timeZone` keeps it.   |
| `namespaceSet` | `NamespaceRecorder` | none                          | The request's `createNamespaceSet(i18n)` ([namespaces](Split-Namespaces-Reference#server-rendering-createnamespaceseti18n-and-hydratenamespacesi18n-state), server rendering). Each `useTranslations(namespace)` below calls `set.record(locale, namespace)`, so the page sends the namespaces this request rendered with, and nothing another request did. `NamespaceRecorder` is `{ record(locale, namespace): void }`. |
| `children` | `ReactNode`      | none                                  | The subtree that can use the hooks.                                                                                                                                                                                                                                                                                       |

A hook called outside a provider throws `[typedintl] Missing <IntlProvider>`. The context lives under a global `Symbol.for` key, so two copies of `@typedintl/core` in one app (a dependency that bundles its own) share it: `useTranslations()` from one finds the `<IntlProvider>` of the other. Copies that use different copies of React keep their own context, since a context works only with the React that made it. In development, two different versions log a warning: install one version.

## Hooks

### `useTranslations`

```typescript
function useTranslations<TWords>(namespace: Namespace<TWords>): ReactTranslationFn<TWords>;
function useTranslations<TWords, const TSubtree>(
  namespace: Namespace<TWords>,
  subtree: TSubtree,
): ReactTranslationFn<TWords[TSubtree]>;
function useTranslations(): ReactTranslationFn<Catalog>;
function useTranslations<const TScope>(
  namespace: TScope,
): ReactTranslationFn<Catalog[TScope]>;
function useTranslations(
  promise: Promise<unknown>,
): ReactTranslationFn<Catalog>;
function useTranslations<const TScope>(
  namespace: TScope,
  promise: Promise<unknown>,
): ReactTranslationFn<Catalog[TScope]>;
```

Returns the typed `t` for the nearest provider. Pass a [namespace](Split-Namespaces-Reference) import (`useTranslations(checkout)`, typed by its words) and optionally a `subtree` inside it (`useTranslations(checkout, "payment")`), or a string to scope keys to a catalog subtree. A namespace that has not loaded for the rendered locale suspends the component until it has. Pass a `promise` (typically `intl.loadNamespace(...)`) to suspend until it settles; both require React 19's `use`, and on React 18 they throw `[typedintl] useTranslations needs React 19 to wait for a promise or an unloaded namespace (on React 18, preload it)`: preload the namespace before rendering there. The function keeps its identity across unrelated re-renders and changes only when its output can change (a locale switch, a namespace loaded), so it is safe in dependency arrays and as a prop to memoized children.

`ReactTranslationFn` is `TranslationFn` with rich-text results rendered as `ReactNode`, so a tag renderer can return JSX.

```tsx
import { createIntl } from "@typedintl/core";
import { createReactIntl } from "@typedintl/core/providers/react";

const en = {
  cart: { title: "Your cart", terms: "I accept the <link>terms</link>" },
} as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });
const { IntlProvider, useTranslations } = createReactIntl(intl);

function Cart() {
  const t = useTranslations("cart");
  return (
    <section>
      <h2>{t("title")}</h2>
      <p>
        {t("terms", { link: (children) => <a href="/terms">{children}</a> })}
      </p>
    </section>
  );
}

export const App = () => (
  <IntlProvider>
    <Cart />
  </IntlProvider>
);
```

### `useLocale`

```typescript
function useLocale(): readonly [
  locale: TLocale,
  setLocale: (locale: TLocale) => Promise<void>,
];
```

The active locale and a setter that switches it (loading the catalog if needed). The tuple and the setter are referentially stable until the locale changes.

### `useOnLocaleChange`

```typescript
function useOnLocaleChange(callback: (locale: TLocale) => void): void;
```

Run an effect-like callback after the rendered locale changes (not on mount): update `document.documentElement.lang`, reset a form, report analytics. The latest `callback` is used without re-subscribing.

### `useNow`

```typescript
function useNow(options?: { updateInterval?: number }): Date;
```

The current time for relative-date formatting. Without `updateInterval` it returns the provider's `now` (hydration-safe) or the mount time; with it, the component re-renders every `updateInterval` milliseconds with a fresh `Date`. `0` or omitted disables the timer.

## `<T>`

```typescript
function T(
  props:
    | { id: Key; params?: Params }
    | { msg: MessageDescriptor; params?: Params },
): ReactNode;
```

Render a message as a component. Use `id` for a catalog key or `msg` for a [descriptor](Core-Reference#msg) (which carries its own params; `params` overrides them). `params` is required exactly when the message has required params, and rich-text renderers go in `params`.

```tsx
import { createIntl } from "@typedintl/core";
import { IntlProvider, T } from "@typedintl/core/providers/react";

const en = { greeting: "Hello {name}" } as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

export const Greeting = () => (
  <IntlProvider intl={intl}>
    <T id="greeting" params={{ name: "Ada" }} />
  </IntlProvider>
);
```

## `defineI18n(options)`

The [core `defineI18n`](Core-Reference#definei18noptions) plus `IntlProvider`, `useTranslations`, `useLocale`, `useOnLocaleChange`, `T` and `useNow` bound to its instance, like `createReactIntl`. No `Register` augmentation is needed. `glob`, `LocaleOf` and `AssertLocales` are re-exported.

```tsx group="react"
// i18n.ts
import { defineI18n } from "@typedintl/core/providers/react";

export const i18n = defineI18n({
  messages: { hello: "Hello, {name}!" },
  load: { de: { hello: "Hallo, {name}!" } },
});
export const { IntlProvider, useTranslations, useLocale } = i18n;

// App.tsx
import { useTranslations } from "./i18n";

export function App() {
  const t = useTranslations();
  return <p>{t("hello", { name: "Ada" })}</p>;
}

// main.tsx
// Activate the stored or browser locale before the first render.
import { createRoot } from "react-dom/client";
import { App } from "./App";
import { i18n, IntlProvider } from "./i18n";

void i18n.ready().then(() =>
  createRoot(document.getElementById("root")!).render(
    <IntlProvider>
      <App />
    </IntlProvider>,
  ),
);
```

The options are those of the core function, including `syntax` (only the simple syntax is built in; pass `icuSyntax` for ICU) and `errors`.

### `useErrorClient(options?)`

```typescript
function useErrorClient(options?: { readonly suspense?: boolean }): ErrorClient<TRegistry>;
```

With `errors: bindErrors(registry)` (see the [error contract](Error-Contract#with-definei18n)), the result also has `errors`, an error client bound to the instance, and `useErrorClient()`. The hook returns the error client of the nearest `IntlProvider`'s instance. It re-renders on locale change and returns a new client then, so `present()` and `message()` results memoized on the client recompute in the new language.

```tsx
// errors-i18n.ts
import { bindErrors, defineErrors, errorMessages } from "@typedintl/core/errors";
import { defineI18n } from "@typedintl/core/providers/react";

const apiErrors = defineErrors({
  name: "shop-api",
  version: "1.0.0",
  domains: ["cart"],
  codes: { "cart.empty": { status: 409 } },
});
const errors = errorMessages(apiErrors)({
  cart: { empty: { message: "Your cart is empty." } },
  generic: {
    client: { message: "That didn't work." },
    server: { title: "Something went wrong", message: "Try again in a moment." },
    network: { title: "You're offline", message: "Check your connection." },
  },
  support: "Error ID: {id}",
});

export const { IntlProvider, useErrorClient } = defineI18n({
  messages: { errors },
  errors: bindErrors(apiErrors),
});

// ProblemBanner.tsx
import { useMemo } from "react";
import { useErrorClient } from "./errors-i18n";

export function ProblemBanner({ body }: { readonly body: unknown }) {
  const errors = useErrorClient();
  const { title, message, supportText } = useMemo(
    () => errors.present(errors.from(body)),
    [errors, body],
  );
  return (
    <div role="alert">
      {title === undefined ? null : <strong>{title}</strong>}
      <p>{message}</p>
      {supportText === undefined ? null : <small>{supportText}</small>}
    </div>
  );
}
```

With `namespace: [errors, sharedErrors]` in `bindErrors`, every namespace in the list is loaded for the client. A registry with context params needs `bindErrors(registry, { context })`; a function there is read on every message, so it can return values from the current screen.

**Waiting.** `useErrorClient()` never suspends on a client render. For the messages of an error namespace value (`bindErrors(registry, { namespace })`) it starts loading them at mount and renders again when they arrive; on the server and during hydration it waits for an unloaded error namespace, as `useTranslations` does (on React 18 that throws an error that says to preload the namespace). `useErrorClient({ suspense: true })` waits for the registry and those messages too (React 19, under `Suspense`; on React 18 it throws an error that names the option and React 19).

**A registry given as a loader.** With `bindErrors(() => import("./api-errors"))` the hook does not load the registry at mount. The client's first use (`parse()`, `present()`, …) or `preload()` starts the load, and the component renders again when the registry arrives, so a component that only uses the client in an event handler causes no registry load. A non-suspending hook never causes a hydration mismatch: on the server and while the browser hydrates it renders the generic copy, loaded or not, and renders the real message right after hydration; a client a component kept from that render (in an event handler) gives real results afterwards. The correct message in the server-rendered HTML needs `useErrorClient({ suspense: true })`.

```tsx
// api-errors.ts
import { defineErrors } from "@typedintl/core/errors/registry";

export const apiErrors = defineErrors({
  name: "shop-api",
  version: "1.0.0",
  domains: ["cart"],
  codes: { "cart.empty": { status: 409 } },
});

// errors-i18n.ts
import { bindErrors, errorMessages } from "@typedintl/core/errors";
import { defineI18n } from "@typedintl/core/providers/react";
import type { apiErrors } from "./api-errors";

const errors = errorMessages<typeof apiErrors>()({
  cart: { empty: { message: "Your cart is empty." } },
  generic: {
    client: { message: "That didn't work." },
    server: { title: "Something went wrong", message: "Try again in a moment." },
    network: { title: "You're offline", message: "Check your connection." },
  },
  support: "Error ID: {id}",
});

export const { IntlProvider, useErrorClient } = defineI18n({
  messages: { errors },
  errors: bindErrors(() => import("./api-errors")),
});
```

Check the catalog with the [type-only `errorMessages`](Errors-Reference#errormessagesregistry-syntax), so it does not import the registry's value and put it back in the first load.

## TanStack Start

`@typedintl/core/providers/tanstack-start` exports two middlewares for `createStart`, `localeStep` and `routeChunks`, and `setupNamespaceHydration` for [namespaces](Split-Namespaces-Reference#tanstack-start-setupnamespacehydrationrouter-options):

- `localeMiddleware(i18n, options?)`, a request middleware. It detects the locale (for a server function call, the locale the page sent in the `x-typedintl-locale` header; otherwise `preferred`, then the first path segment after `basePath`, then the `locale` cookie, then `Accept-Language`, then the default), loads its catalog, runs the request inside `runWithLocale` (so `getRequestLocale()` works in loaders and server functions) and adds `Vary` for the headers detection read (`Accept-Language`, `Cookie`, and `x-typedintl-locale` on server function calls). A locale from the path adds no `Vary`. With `redirect`, a page request whose path does not name its locale exactly is redirected to the URL that does; a server function call is never redirected.
- `localeFunctionMiddleware(i18n)`, a function middleware. Server functions called from the browser send the locale the page shows in the `x-typedintl-locale` header (`LOCALE_HEADER`), so they run in that locale instead of one detected from the cookie or `Accept-Language`. Calls made during server rendering already run in the page request's locale and send nothing. `localeMiddleware` accepts the header only on a request Start marks as a server function call (`handlerType: "serverFn"`, set from the request's path, not from a header a client can send), and only when it is exactly one of the configured locales.
- `localeStep(i18n, options?)`: the same decision as a step an app calls between its own request steps (after reading a session, say). Each call takes Start's middleware options plus an optional `preferred` for that call (a locale, a function of the request, or `null`), and returns `{ locale, source, pathname, ignored, redirect, run(next) }`. The redirect is handed back, not thrown, so the app can add its cookies or send another target; `run(next)` runs the rest of the request in the locale as the middleware does.
- `routeChunks(router)`: the chunks Start preloads for the matched routes, for `namespacePreloadLinks(set, { code: routeChunks(router), locale })` ([Preload hints](Split-Namespaces-Reference#preload-hints)). `[]` in the browser and in development.

```ts group="react"
// start.ts
import { createStart } from "@tanstack/react-start";
import {
  localeFunctionMiddleware,
  localeMiddleware,
} from "@typedintl/core/providers/tanstack-start";
import { i18n } from "./i18n";

export const startInstance = createStart(() => ({
  requestMiddleware: [localeMiddleware(i18n)],
  functionMiddleware: [localeFunctionMiddleware(i18n)],
}));
```

| Option      | Default    | Description                                      |
| ----------- | ---------- | ------------------------------------------------ |
| `cookie`    | `"locale"` | Locale cookie name; `false` ignores cookies.     |
| `path`      | `true`     | Detect from the first path segment after `basePath` (`/$locale`). On with `redirect`. |
| `preferred` | none       | `(request) => locale \| null \| undefined`, may be async: the user's own choice (an account's language), checked first; a page in another locale redirects to it. Not called for a request routing leaves alone. One that throws or answers something other than a string is logged and ignored. |
| `basePath`, `redirect`, `ignoredPaths`, `trailingSlash` | none | Locale routing, as in [`createLocaleMiddleware`](Server-Reference#createlocalemiddlewareconfig): the path the app is served under, redirects to the URL that names the locale (`307` when detection decided, `308` for a case fix), prefixes never redirected (static files and `/.well-known/` are skipped on their own), and whether redirect URLs end with a slash. |

The middlewares are typed structurally, so `@tanstack/react-start` is not a dependency, and the server-only code is imported on the first request, so `start.ts` stays safe to bundle for the browser.

## `createReactIntl(intl)`

```typescript
function createReactIntl<TCatalog, TLocale, TSyntaxId>(
  intl: IntlInstance<TCatalog, TLocale, TSyntaxId>,
): ReactIntl<TCatalog, TLocale, TSyntaxId>;
```

Returns `{ IntlProvider, useTranslations, useLocale, T, useOnLocaleChange, useNow }` typed against `intl`, with `IntlProvider` already bound (no `intl` prop). Use it when you do not want to register the instance globally.

```tsx
import { createIntl } from "@typedintl/core";
import { createReactIntl } from "@typedintl/core/providers/react";

const en = { title: "Hello" } as const;
export const intl = createIntl({ defaultLocale: "en", locales: { en } });
export const { IntlProvider, useTranslations, useLocale, T } =
  createReactIntl(intl);
```

## `createReactI18n(i18n)`

```typescript
function createReactI18n<TCatalog, TLocale, TDefault, TSyntaxId, TRegistry>(
  i18n: I18n<TCatalog, TLocale, TDefault, TSyntaxId, TRegistry>,
): ReactI18n<TCatalog, TLocale, TDefault, TSyntaxId, TRegistry>;
```

Adds the bound React API to an instance from `defineI18n` of `@typedintl/core` or of `@typedintl/core/syntax/icu`: `IntlProvider`, `useTranslations`, `useLocale`, `useOnLocaleChange`, `T` and `useNow`, plus [`useErrorClient`](#useerrorclient) when the instance has an `errors` binding. `defineI18n` from `@typedintl/core/providers/react` is `createReactI18n(defineI18n(options))`. Use it with the ICU entry, whose `defineI18n` defaults to `icuSyntax` and leaves the simple syntax out of the bundle:

```tsx
import { createReactI18n } from "@typedintl/core/providers/react";
import { defineI18n } from "@typedintl/core/syntax/icu";

const en = { hi: "Hi {name}" } as const;
export const i18n = createReactI18n(defineI18n({ messages: en }));
export const { IntlProvider, useTranslations, T } = i18n;
```

Keys and params are typed as with `defineI18n`, and `useErrorClient()` returns the typed error client. `defineI18n` from `@typedintl/core/syntax/icu` accepts only an adapter as `syntax`, and its `config.syntax` must be `"icu"` (or absent): a `"simple"` config is a type error, and a development-time error if types are bypassed.

## Also exported

`IntlContext` (the React context, `IntlContextValue = { intl, now?, namespaceSet? }`, one per realm; prefer the hooks), `glob` and the types `LocaleOf` and `AssertLocales` (re-exported from `@typedintl/core`), and the types `IntlProviderProps`, `NamespaceRecorder`, `ReactTranslationFn`, `ReactIntl`, `ReactI18n`, `ReactErrorsPart`, `TProps` and `UseNowOptions`.

## Related

- [`@typedintl/core/providers/next`](Next.js-Reference): the same exports plus server APIs for the App Router
- [Testing components](Testing#testing-react-components)
- [Formatting](Formatting): `useNow` with relative times
