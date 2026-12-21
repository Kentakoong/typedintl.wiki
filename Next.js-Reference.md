The Next.js integration: one `createNextIntl` call returns server translations, client hooks, a localized `Link`, router helpers and typed routes. It supports the App Router on Next.js 14, 15 and 16 and needs `react` and `next` as peer dependencies. Guide: [Next.js](Integrating-with-Next.js).

```tsx
import { createNextIntl } from "@typedintl/core/providers/next";
```

For a TypeScript app with `"module": "esnext"`, set `"moduleResolution": "bundler"` in `tsconfig.json`. The legacy `"node"` setting cannot resolve the package's subpath exports.

## One import, two builds

`@typedintl/core/providers/next` resolves to a **server build** under the `react-server` export condition (Server Components, `generateMetadata`, route handlers rendered by RSC) and to a **client build** everywhere else (Client Components, SSR of client components, the browser). Both builds export the same names and `createNextIntl` returns the same shape, so one shared `i18n.ts` works in both module graphs.

| API                                                                               | Server build (Server Components)           | Client build                                                    |
| --------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------- |
| `getTranslations`, `getLocale`                                                    | real, async                                | real, uses the client instance                                  |
| `getMessages`                                                                     | real, async                                | rejects (a server API)                                          |
| `setRequestLocale`                                                                | pins the locale for the request; throws a `RangeError` for an unlisted locale | switches the client instance in the browser; a no-op during SSR |
| `Link`, `getPathname`, `routes`                                                   | real                                       | real                                                            |
| `useTranslations`, `useLocale`, `useNow`, `useOnLocaleChange`, `T`, `IntlContext` | throw `[typedintl] <name> is a client API` | real                                                            |
| `IntlProvider`                                                                    | throws (client only)                     | real provider                                                   |
| `usePathname`, `useRouter`                                                        | throw (client only)                        | real                                                            |

Render `IntlProvider` inside a `"use client"` wrapper. A Server Component can render that wrapper and pass it the result of `getMessages()`. Calling the server build of `IntlProvider` directly throws.

## `createNextIntl(i18n, options?)` / `createNextIntl(config)`

```typescript
function createNextIntl<TCatalog, TLocale, TSyntaxId, TPathnames>(
  i18n: NextI18nSource<TCatalog, TLocale, TSyntaxId>, // a defineI18n result
  options?: NextIntlOptions<TLocale, TPathnames>,
): NextIntlInstance<TCatalog, TLocale, TSyntaxId, TPathnames>;
function createNextIntl<TLocales, TDefaultLocale, TSyntax, TPathnames>(
  config: NextIntlConfig<TLocales, TDefaultLocale, TSyntax, TPathnames>,
): NextIntlInstance<...>;
```

Aliases with the same implementation: `createNextClientIntl` and `createNextServerIntl` (both builds export both names).

**From `defineI18n`** (recommended). Pass the result of [`defineI18n`](Core-Reference#definei18noptions) from `"@typedintl/core"` or `"@typedintl/core/providers/react"`: its catalogs or namespaces (`load: namespaces()`), `load`, syntax, fallbacks, `onMissing`, `timeZone` and `errors` binding are reused, so `typedintl.config.ts` stays the one source of locales. `options` takes the routing options from the table below (`prefixMode`, `pathnames`, `routes`, `navigation`, `getRootParamLocale`, `resolveLocale`) and `timeZone`, which overrides the one of `defineI18n`.

```ts
import NextLink from "next/link";
import { defineI18n } from "@typedintl/core";
import { createNextIntl } from "@typedintl/core/providers/next";
import { icuSyntax } from "@typedintl/core/syntax/icu";

const en = { home: { title: "Home" } } as const;
const de = { home: { title: "Start" } } as const;

export const i18n = defineI18n({
  config: { locales: ["en", "de"], syntax: "icu" },
  messages: en,
  load: { de },
  syntax: icuSyntax,
});
export const { getTranslations, Link, routes } = createNextIntl(i18n, {
  prefixMode: "always",
  navigation: { Link: NextLink },
});
```

**From a config.** The same options in one object, with the catalogs inline:

`NextIntlConfig` takes the [`createIntl` options](Core-Reference#createintloptions) except `locale` (`defaultLocale`, `locales`, `syntax`, `load`, `fallbackLocale`, `onMissing`, `missing`, `timeZone`) plus:

| Option               | Type                                                        | Default       | Description                                                                                                                                                                                                                                                                                                           |
| -------------------- | ----------------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prefixMode`         | `"as-needed" \| "always" \| "never"`                        | `"as-needed"` | URL prefix strategy of the generated route table (see [`defineLocalizedRoutes`](SEO-Reference#definelocalizedroutesconfig)).                                                                                                                                                                                          |
| `pathnames`          | `Record<string, string \| Record<locale, string>>`          | none          | Localized pathnames of the generated route table. With them, `Link`, `getPathname` and `getSeoMetadata` only accept these keys.                                                                                                                                                                                       |
| `routes`             | `LocalizedRoutes`                                           | generated     | A prebuilt route table; when given, `prefixMode` and `pathnames` are not used.                                                                                                                                                                                                                                        |
| `navigation`         | `NextNavigationAdapter`                                     | none          | Next.js primitives: `Link` (pass `next/link`; defaults to a plain `<a>`), `usePathname`, `useRouter` (default to `next/navigation` in the client build), `getLocale` and `onLocaleChange`. Your `getLocale` replaces the built-in one (the client instance's locale, or the request locale) for links and the router. |
| `getRootParamLocale` | `() => string \| undefined \| Promise<string \| undefined>` | none          | **Server only.** Read the locale from Next 15+ root params when `setRequestLocale()` was not called: `() => import("next/root-params").then((p) => p.locale())`. Keeps Next 14 working.                                                                                                                               |
| `resolveLocale`      | `() => string \| undefined \| Promise<string \| undefined>` | none          | **Server only.** Last-resort resolver (headers or cookies), consulted after `getRootParamLocale`. Unsupported values fall back to `defaultLocale`.                                                                                                                                                                    |

**Server locale resolution** for `getLocale()` and `getTranslations()`: `setRequestLocale()`, then an enclosing `runWithLocale()` scope, then `getRootParamLocale()`, then `resolveLocale()`, then `defaultLocale`.

### The returned instance

| Member                                            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `getTranslations(...)`                            | Async translations for Server Components, `generateMetadata` and `"use cache"` functions (see [below](#gettranslations)).                                                                                                                                                                                                                                                                                                                               |
| `getLocale()`                                     | `() => Promise<TLocale>`: the request locale (server) or the client instance's locale (client).                                                                                                                                                                                                                                                                                                                                                         |
| `getMessages({ locale?, namespaces? })`           | Server: the request locale's (or `locale`'s) messages for `<IntlProvider messages>` (see [below](#getmessages)). Client: rejects.                                                                                                                                                                                                                                                                                                                       |
| `setRequestLocale(locale)`                        | Server: pin the locale for the current request so `getTranslations()` needs no `params`; throws outside a Server Component request scope and for a conflicting `runWithLocale()` scope (use `runWithLocale` in route handlers and Server Actions). Client: switch the client instance's locale in the browser; during server rendering it is a no-op (the client instance is shared between requests there; use `<IntlProvider locale>` or `messages`). |
| `IntlProvider`                                    | Client: `<IntlProvider>` bound to the client instance (props `intl?`, `locale?`, `messages?`, `now?`, `children`; `locale` defaults to the locale of `messages`). The server build throws if called directly.                                                                                                                                                                                                                                                                |
| `useTranslations(namespace?, promise?)`           | Client-only typed hook (see [React](React-Reference#usetranslations)); `useTranslations(checkout)` and `useTranslations(checkout, "payment")` take a [namespace](Split-Namespaces-Reference) import.                                                                                                                                                                                                                                                                                                                                                                                  |
| `useLocale()`                                     | Client-only `[locale, setLocale]`.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `routes`                                          | The bound route table (`withLocale`, `withoutLocale`, `match`, `getAvailableLocales`, `locales`, ...). See [`@typedintl/core/seo`](SEO-Reference#localizedroutes).                                                                                                                                                                                                                                                                                            |
| `Link`, `usePathname`, `useRouter`, `getPathname` | The [localized navigation](#localized-navigation).                                                                                                                                                                                                                                                                                                                                                                                                      |
| `getErrorClient({ locale? })`                     | Only when the `defineI18n` result has `errors: bindErrors(registry)`. Resolves to an [error client](Errors-Reference) (after its registry loads, when the binding gives a loader) in the request locale (server) or the client instance's locale (client), or in `locale`, its catalog loaded. Use it in Server Components, route handlers and Server Actions.                                                                                                                                                      |
| `useErrorClient(options?)`                        | Only with an `errors` binding. Client-only: the error client of the nearest `IntlProvider`'s locale, recreated when the locale changes (throws on the server; use `getErrorClient()` there). It loads the error namespace's messages itself, never suspends unless `{ suspense: true }` (React 19), and for a registry given as a loader renders again when the registry arrives, as in [React](React-Reference#useerrorclientoptions).                                                                                                                                                                                                                                                                                          |

### `getTranslations`

```typescript
getTranslations(ns): Promise<t>;                             // a namespace import, loaded first
getTranslations(ns, subtree): Promise<t>;                    // keys below subtree
getTranslations({ locale, namespace: ns }): Promise<t>;      // a namespace in an explicit locale
getTranslations(): Promise<t>;
getTranslations(namespace): Promise<t>;                      // scoped keys
getTranslations({ locale, namespace? }): Promise<t>;         // explicit locale
```

`t` is a `ReactTranslationFn` for that scope. Given a [namespace](Split-Namespaces-Reference) import (`await getTranslations(checkout)`), `t` is typed by its words, and the call waits for them in the request locale; the server loads each namespace once per process. An explicit `locale` does not change the request locale and must be one of `locales` (otherwise it throws `RangeError: getTranslations(): unsupported locale "x"`). Instances are cached per request and locale; with `load`, the locale catalog is loaded before returning.

```tsx
import { createNextIntl } from "@typedintl/core/providers/next";

const en = { home: { title: "Home" } } as const;
const de = { home: { title: "Start" } };

export const { getTranslations, setRequestLocale } = createNextIntl({
  defaultLocale: "en",
  locales: { en, de },
});

export async function generateMetadata({
  params,
}: {
  params: Promise<{ locale: string }>;
}) {
  const { locale } = await params;
  const t = await getTranslations({
    locale: locale === "de" ? "de" : "en",
    namespace: "home",
  });
  return { title: t("title") };
}

export default async function Page() {
  setRequestLocale("en");
  const t = await getTranslations("home");
  return <h1>{t("title")}</h1>;
}
```

The server build loads each lazy locale's catalog once per process and shares it between requests, together with the lazy locales of its fallback chain (a `de-AT` request also loads `de`, `fallbackLocale` and `defaultLocale` when they are lazy); the per-request instances only pin the locale.

### `getMessages`

```typescript
getMessages(options?: { locale?, namespaces? }): Promise<ClientMessages<TLocale>>;
```

Client Components translate with the client instance, which only bundles the catalogs in `locales`. For a locale that `load` fetches on demand, the server hands the client its messages instead: call `getMessages()` in a Server Component (usually the `[locale]` layout) and pass the result to the client `<IntlProvider messages>`. The subtree then renders in that locale on the server and in the browser with an instance of its own, so concurrent requests never share it, and hydration matches.

- `locale` defaults to the request locale; an unsupported one throws like `getTranslations`.
- `namespaces` limits the messages to those top-level (or dotted) scopes, so a page ships only what its Client Components use. Without it the whole catalog is sent.
- For a locale bundled in `locales` the catalog is empty (the client has it already), and `IntlProvider` ignores it.
- With ICU and the build plugin, the precompiled messages travel in `messages.icu`, so the client still formats them without the ICU parser.

`ClientMessages` (`{ locale, catalog, icu? }`) is plain data, safe to pass from a Server Component to a Client Component.

With `load: namespaces()`, the words of Client Components travel with the page instead: `withTypedintl` (from `@typedintl/cli/next`) wraps each route segment whose Client Components import namespaces, and the segment sends their words, in the request's locale, with its RSC payload, so the browser has them before hydration and on a client navigation. `getMessages()` then gives the provider its locale. See [Layout and provider](Integrating-with-Next.js#4-layout-and-provider).

```tsx group="messages"
// i18n.ts
import { defineI18n } from "@typedintl/core";
import { createNextIntl } from "@typedintl/core/providers/next";

const en = { common: { hi: "Hi" }, checkout: { pay: "Pay" } } as const;

export const i18n = defineI18n({
  config: { locales: ["en", "de"] },
  messages: en,
  load: { de: () => import("./de") }, // not in the client bundle
});
export const { getMessages, IntlProvider, useTranslations, routes } = createNextIntl(i18n);
// de.ts
export const common = { hi: "Hallo" };
export const checkout = { pay: "Bezahlen" };
// app/[locale]/providers.tsx
"use client";
import type { ReactNode } from "react";
import type { ClientMessages } from "@typedintl/core/providers/next";
import { IntlProvider } from "../../i18n";

export function Providers(props: {
  messages: ClientMessages<"en" | "de">;
  children: ReactNode;
}) {
  return (
    <IntlProvider messages={props.messages}>{props.children}</IntlProvider>
  );
}
// app/[locale]/layout.tsx
import type { ReactNode } from "react";
import { notFound } from "next/navigation";
import { getMessages, i18n } from "../../i18n";
import { Providers } from "./providers";

export default async function Layout({ children, params }: {
  children: ReactNode;
  params: Promise<{ locale: string }>;
}) {
  const { locale } = await params;
  if (!i18n.isLocale(locale)) notFound();
  return (
    <html lang={locale}>
      <body>
        <Providers messages={await getMessages({ locale, namespaces: ["common"] })}>
          {children}
        </Providers>
      </body>
    </html>
  );
}
```

## Localized navigation

`createNextIntl` builds these from `routes`; `createLocalizedNavigation(routesOrConfig, adapter?)` creates the same helpers directly from a `defineLocalizedRoutes` result (or its config) when you do not need the rest. The standalone `Link` export localizes without a route table: it prefixes a root-relative `href` with `/<locale>`, and adds no prefix when the locale (from `props.locale` or the request) is not a plain path segment (only ASCII letters, digits, `-` and `_`), so a request locale such as `/evil.example` cannot turn `/about` into `//evil.example/about`.

### `Link`

Renders `adapter.Link` (usually `next/link`) with a localized `href`. All other anchor attributes pass through.

| Prop                                       | Type                     | Default                                        | Description                                                                                                                                                                                                                       |
| ------------------------------------------ | ------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `href`                                     | `string`                 | required                                       | An internal pathname (a route key such as `"/users/[id]"`) to localize, or an external, hash or query href passed through unchanged. Schemes other than http(s), mailto and tel (such as `javascript:`) render without an `href`. |
| `locale`                                   | `TLocale`                | the active (client) or request (server) locale | Target locale. In `"as-needed"` mode a link that switches to the default locale keeps its `/<locale>` prefix (`/en/about`), so the proxy records the switch in the cookie before redirecting to `/about`.                         |
| `params`                                   | `Record<string, string>` | none                                           | Values for dynamic segments such as `[id]`.                                                                                                                                                                                       |
| `routes`                                   | `LocalizedRouteHelpers`  | the bound table                                | Route table to localize with.                                                                                                                                                                                                     |
| `prefetch`, `replace`, `scroll`, `shallow` | as Next's `Link`         | none                                           | Forwarded to the adapter `Link`.                                                                                                                                                                                                  |

### Router and pathname

| Member                                   | Description                                                                                                                                                                                              |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `usePathname()`                          | Client only: the current pathname **without** the locale prefix. Pair it with `Link` and `locale` to build a language switcher.                                                                          |
| `useRouter()`                            | Client only: `{ push, replace, prefetch, back, forward, refresh }`. `push`, `replace` and `prefetch` take `(href, { locale?, params?, scroll? })`; a different `locale` also switches the client locale. |
| `getPathname({ href, locale, params? })` | Localize `href` without rendering, for `redirect()` or metadata. External http(s), mailto and tel URLs pass through; other schemes (`javascript:`, `data:`) throw.                                       |

```tsx
import { redirect } from "next/navigation";
import { createNextIntl } from "@typedintl/core/providers/next";

const en = { title: "Home" } as const;
const { getPathname } = createNextIntl({
  defaultLocale: "en",
  locales: { en, de: { title: "Start" } },
  prefixMode: "always",
  pathnames: { "/checkout": { en: "/checkout", de: "/kasse" } },
});

export function goToCheckout(): never {
  redirect(getPathname({ href: "/checkout", locale: "de" })); // "/de/kasse"
}
```

## `createProxy(i18n, options)`

From `@typedintl/core/providers/next/proxy`, which also exports the types `CreateProxyOptions` and `ProxyRequest`. Builds the Next.js `proxy.ts` (or `middleware.ts`) for localized routes, in every prefix mode (`"always"`, `"as-needed"`, `"never"`).

A URL names its locale with a `/<locale>` prefix (`/de/kasse`) or with a pathname only that locale uses (`/kasse`). For any other URL (`/`, `/checkout`, and every URL in `"never"` mode) the locale is detected: the cookie, then `Accept-Language`, then the default locale. Then:

1. If the request is already the public URL for that locale, it is rewritten to the internal `[locale]` route (`/de/kasse` to `/de/checkout`; `/about` to `/en/about` for the default locale in `"as-needed"` mode).
2. Otherwise it is redirected to the public URL: the internal slug (`/de/checkout`), a missing or superfluous prefix, or in `"never"` mode a `/<locale>` prefix, which switches the locale (`/de/blog` to `/blog`, with the cookie set to `de`).

| The locale came from                  | Redirect status                                        | `Set-Cookie`                                  | `Vary`                                                       |
| ------------------------------------- | ------------------------------------------------------ | --------------------------------------------- | ------------------------------------------------------------ |
| The URL                               | 308 when the target URL names the locale too, else 307 | Only when the cookie holds a different locale | None                                                         |
| Detection (cookie, `Accept-Language`) | 307, with `Cache-Control: no-store`                    | None                                          | `Accept-Language, Cookie` (no `Cookie` with `cookie: false`) |
| `preferred`                           | 307, with `Cache-Control: no-store`                    | Set to the preferred locale                   | `Cookie`                                                     |

A redirect is permanent only when it depends on nothing but the URL and its target names the locale, so a cached redirect never skips a cookie update, and one that depends on detection or `preferred` is never cached for another visitor. Escapes of unreserved characters in a path are decoded before it is matched (`/%64e/kasse` is `/de/kasse`, and is redirected to that spelling with `Cache-Control: private`); an encoded `%2F` is never a separator. Pages whose URL names the locale carry no `Vary` and stay cacheable. The `basePath` (`nextUrl.basePath`) is kept on every URL the proxy builds. Domain-based routing (one domain per locale) is not supported.

```ts group="messages"
// proxy.ts
import { createProxy } from "@typedintl/core/providers/next/proxy";
import { i18n, routes } from "./i18n";

export const proxy = createProxy(i18n, { routes });
export const config = { matcher: ["/((?!api|_next|.*\\..*).*)"] };
```

| Option            | Type                                        | Default                                       | Description                                                                                                                                                                                                                                                              |
| ----------------- | ------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `routes`          | `LocalizedRouteHelpers`                     | required                                      | `routes` from `createNextIntl`, or `defineLocalizedRoutes(...)`. Its `prefixMode` and `trailingSlash` apply.                                                                                                                                                             |
| `cookie`          | `string \| SetLocaleCookieOptions \| false` | `"locale"` (`Path=/; SameSite=Lax`, one year) | The locale cookie: its name, or its name and attributes ([`SetLocaleCookieOptions`](Server-Reference#setlocalecookieoptions): `name`, `domain`, `path`, `maxAge`, `sameSite`, `secure`, `httpOnly`). `maxAge` defaults to one year. `false` neither reads nor writes it. |
| `localeDetection` | `boolean`                                   | `true`                                        | Detect the locale for URLs that name none. `false` serves them in the default locale and never reads or writes the cookie.                                                                                                                                               |
| `preferred`       | `(request) => string \| null \| undefined \| Promise<...>` | none                                  | The user's own choice (an account's language), over the URL's locale and detection. A URL in another locale is redirected to the chosen one's and the cookie is set to it. Return `null` or `undefined` to fall through. The proxy returns a promise when `preferred` does; one that throws, rejects or answers no string is logged and ignored. Not called for `ignoredPaths`. |
| `ignoredPaths`    | `readonly string[] \| (pathname) => boolean` | `[]`                                        | Paths passed through untouched (no rewrite, redirect or cookie), relative to the `basePath`: a prefix covers itself and everything under it (`"/api"` covers `/api/users`). For paths the `matcher` cannot express.                                                     |

```ts
// src/proxy-options.ts
import { createProxy } from "@typedintl/core/providers/next/proxy";
import { defineLocalizedRoutes } from "@typedintl/core/seo";

const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
});

export const proxy = createProxy(routes, {
  routes,
  cookie: {
    name: "NEXT_LOCALE",
    domain: ".example.com",
    secure: true,
    maxAge: 60 * 60 * 24 * 30,
  },
});
```

`i18n` is anything with `locales` and `defaultLocale`: pass the `defineI18n()` result (the documented form). `createProxy(routes, { routes })` also works, since the route table has both.

The proxy takes any Fetch `Request` (`NextRequest` is one; its `nextUrl.pathname` is used when present, so a `basePath` is excluded from matching and added back to every URL it builds) and returns a plain `Response` carrying the headers Next.js reads (`x-middleware-rewrite`, `Location`, `Set-Cookie`, `Vary`), the same ones `NextResponse` sets. The cookie is checked when `createProxy` is called: an invalid name, path, domain or `maxAge`, a `sameSite` other than `Lax`, `Strict` or `None`, or `sameSite: "None"` without `secure: true` throws a `TypeError` there. `@typedintl/core/providers/next/proxy` imports nothing from `next/server`, at runtime or in its types.

## Also exported

`IntlProvider`, `useTranslations`, `useLocale`, `useNow`, `useOnLocaleChange`, `T` and `IntlContext` (the [React exports](React-Reference), real in the client build), the standalone `Link`, `createLocalizedNavigation`, and the types `NextIntlConfig`, `NextIntlInstance`, `NextErrorsPart`, `ClientMessages`, `GetTranslationsFn`, `LocalizedNavigation`, `LocalizedLinkProps`, `LocalizedRouter`, `LocalizedRouterNavigateOptions`, `NextNavigationAdapter` and `NextRouterLike`.

## Related

- [Next.js guide](Integrating-with-Next.js): a complete setup, plus [routing without a locale prefix](Integrating-with-Next.js#without-locale-prefixed-routing)
- [`@typedintl/core/seo`](SEO-Reference): routes, `hreflang` and sitemaps
- [`@typedintl/core/server`](Server-Reference): detection for the proxy
