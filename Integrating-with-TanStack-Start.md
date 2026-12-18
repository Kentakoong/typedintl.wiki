Server-side rendering with TanStack Start (React) and typedintl: the locale lives in the URL (`/$locale/...`), the server detects it for `/`, and the browser hydrates with the same locale the server rendered with.

This guide shows the simplest setup: whole locales, bundled with an eager glob. [`examples/tanstack-start`](https://github.com/Kentakoong/typedintl/tree/main/examples/tanstack-start) is type-checked, passes `typedintl check` and is built in CI; it goes one step further and loads [split namespaces](Split-Namespaces-Reference) per route (`splitNamespaces`, a namespace set per request in `getRouter()`, route loaders that preload, `<IntlProvider namespaceSet>`, `setupNamespaceHydration` and `namespacePreloadLinks`). Use that layout for large catalogs. The i18n setup here is `typedintl.config.ts`, `src/i18n/index.ts` and `src/start.ts`. It uses `@tanstack/react-start` and `@tanstack/react-router` 1.x with Vite. Run it with `pnpm --filter @typedintl-examples/tanstack-start dev`.

## Prerequisites

- `@tanstack/react-start`, `@tanstack/react-router`, React 19, Vite, TypeScript 5.4 or newer.
- `pnpm add @typedintl/core` and `pnpm add -D @typedintl/cli`.

## File layout

```text
typedintl.config.ts        locales, syntax, catalog pattern (the CLI reads it too)
src/
  start.ts                 localeMiddleware(i18n): detection, runWithLocale, Vary;
                           localeFunctionMiddleware(i18n): server functions run in the page's locale
  server-fns.ts            server function that reads the detected locale
  router.tsx               getRouter() (called per request on the server)
  i18n/
    index.ts               defineI18n(...): the ONE module that creates the instance
    seo.ts                 localized route table and <head> tags
    locales/<locale>/<namespace>.ts
    locales/en/index.ts    barrel of the default locale: types every t()
  routes/
    __root.tsx             <html lang dir>
    index.tsx              "/" -> redirect to the detected locale
    $locale/route.tsx      validates the locale, mounts <IntlProvider locale>
    $locale/index.tsx, $locale/checkout.tsx
```

**Why `.ts` catalogs, one file per namespace.** `as const` TypeScript gives typed keys and ICU parameters, and one file per namespace keeps translators' units small.

## 1. Config and instance

```ts
// typedintl.config.ts
import { defineConfig } from "@typedintl/core/config";

// Read by the app (`defineI18n({ config })`) and by the CLI (`typedintl check`).
export default defineConfig({
  locales: ["en", "de"], // the first is the default
  syntax: "icu",
  catalogs: "src/i18n/locales/{locale}/{namespace}.ts",
  include: ["src/**/*.{ts,tsx}"],
  exclude: ["**/node_modules/**", "**/dist/**", "src/routeTree.gen.ts"],
  dynamicPrefixes: ["common.language."],
});
```

```ts
// src/i18n/index.ts
import { defineI18n, glob, type LocaleOf } from "@typedintl/core/providers/react";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import config from "../../typedintl.config";
import * as en from "./locales/en";

// One instance for the server and the browser. `<IntlProvider locale>` renders a request in its
// own locale without touching the shared instance, so concurrent requests never mix languages.
export const i18n = defineI18n({
  config,
  messages: en,
  syntax: icuSyntax,
  // Small catalogs: bundle every locale (`eager`), so the server render and hydration need no
  // async loading. For large ones, drop `eager` and preload the locale in a route loader.
  load: glob(
    import.meta.glob(["./locales/*/*.ts", "!./locales/en/**"], { eager: true }),
  ),
});
export const { IntlProvider, useTranslations, useLocale } = i18n;
export type Locale = LocaleOf<typeof i18n>;
```

```ts
// src/i18n/locales/en/index.ts
export { checkout } from "./checkout";
export { common } from "./common";
export { home } from "./home";
```

The default locale (`en`) is the barrel: it types every `t()` call. `glob()` wraps `import.meta.glob`; with `eager: true` every other locale is bundled, which keeps the server render and hydration free of async loading. This is a good fit for small catalogs. For large ones, drop `eager`, list heavy namespaces in `lazy`, and `await i18n.preload(locale)` in a route loader (on the server the middleware already preloads it). Preloading a locale also loads the lazy locales of its fallback chain (BCP 47 parents, `fallbackLocale`, the default locale).

On the server one instance is shared by concurrent requests, but nothing mutates it: `<IntlProvider locale>` renders a request in its own locale from the first render, and `i18n.forLocale(locale)` gives an immutable view for code outside React, such as `head`. The server-only `setLocale` call inside the provider runs in an effect, so it only happens in the browser.

## 3. Detect the locale on the server

The request middleware runs for every server request (documents, server functions, server routes):

```ts
// src/start.ts
import { createStart } from "@tanstack/react-start";
import {
  localeFunctionMiddleware,
  localeMiddleware,
} from "@typedintl/core/providers/tanstack-start";
import { i18n } from "./i18n";

// `localeMiddleware` runs for every server request: it detects the locale (path, `locale` cookie,
// Accept-Language), keeps it available through `getRequestLocale()` and adds `Vary` when it had
// to negotiate. `localeFunctionMiddleware` makes server functions called from the browser send
// the locale the page shows, so they run in it.
export const startInstance = createStart(() => ({
  requestMiddleware: [localeMiddleware(i18n)],
  functionMiddleware: [localeFunctionMiddleware(i18n)],
}));
```

`localeMiddleware(i18n, { cookie?, path? })` detects the locale from the first path segment (an exact locale, so `/de/...` but not `/design`), then the `locale` cookie, then `Accept-Language`, then the default. It loads that locale's catalog and runs the request inside `runWithLocale`. A locale named by the path needs no `Vary`; a negotiated one gets `Vary: Accept-Language, Cookie`.

A server function called from the browser is a request to a URL without a locale, so on its own it would run in the cookie's or `Accept-Language`'s locale, not the one the page shows. `localeFunctionMiddleware(i18n)` adds the page's locale (`i18n.intl.getLocale()`) to those calls in the `x-typedintl-locale` header (exported as `LOCALE_HEADER`), and `localeMiddleware` uses it for server function requests when it is exactly one of the configured locales (their responses vary on that header too). Calls made during server rendering already run in the page request's locale and send nothing.

A server function exposes the detected locale to routes:

```ts
// src/server-fns.ts
import { createServerFn } from "@tanstack/react-start";
import { getRequestLocale } from "@typedintl/core/server";
import { i18n } from "./i18n";

/** The locale `localeMiddleware` detected for the current request. */
export const getDetectedLocale = createServerFn({ method: "GET" }).handler(
  () => getRequestLocale(i18n.locales) ?? i18n.defaultLocale,
);
```

`/` has no locale, so its route redirects to the detected one (`/de` for `Accept-Language: de` or a `locale=de` cookie):

```tsx
// src/routes/index.tsx
import { createFileRoute, redirect } from "@tanstack/react-router";
import { getDetectedLocale } from "../server-fns";

// `/` has no locale: send the visitor to the locale the middleware detected.
export const Route = createFileRoute("/")({
  beforeLoad: async () => {
    const locale = await getDetectedLocale();
    throw redirect({ to: "/$locale", params: { locale } });
  },
});
```

## 4. The locale layout

```tsx
// src/routes/$locale/route.tsx
import { Outlet, createFileRoute, notFound } from "@tanstack/react-router";
import { LocaleSwitcher } from "../../components/locale-switcher";
import { Nav } from "../../components/nav";
import { IntlProvider, i18n } from "../../i18n";

export const Route = createFileRoute("/$locale")({
  // `params.locale` is any string: narrow it, or 404.
  beforeLoad: ({ params }) => {
    if (!i18n.isLocale(params.locale)) throw notFound();
    return { locale: params.locale };
  },
  component: LocaleLayout,
});

function LocaleLayout() {
  const { locale } = Route.useRouteContext();
  return (
    <IntlProvider locale={locale}>
      <header>
        <Nav />
        <LocaleSwitcher />
      </header>
      <main>
        <Outlet />
      </main>
    </IntlProvider>
  );
}
```

- `beforeLoad` narrows `params.locale` with `i18n.isLocale` or throws `notFound()`, and puts `locale` in the route context for every child.
- `<IntlProvider locale={locale}>` makes the server and the browser render the same text from the URL, so there is **no hydration mismatch**.

```tsx
// src/routes/$locale/index.tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import { i18n, useTranslations } from "../../i18n";
import { seoHead } from "../../i18n/seo";

export const Route = createFileRoute("/$locale/")({
  // `head` runs on the server and the client: `forLocale` is the instance fixed to that locale.
  head: ({ match }) => {
    const locale = match.context.locale;
    const { t } = i18n.forLocale(locale);
    return {
      meta: [
        { title: t("home.title", { name: "Ada" }) },
        ...seoHead(locale, "/").meta,
      ],
      links: seoHead(locale, "/").links,
    };
  },
  component: Home,
});

function Home() {
  const t = useTranslations("home");
  const [count, setCount] = useState(1);
  return (
    <section>
      <h1>{t("title", { name: "Ada" })}</h1>
      <p>{t("subtitle")}</p>
      <p>
        {t("terms", {
          link: (children) => (
            <a href="https://example.com/terms" rel="noreferrer">
              {children}
            </a>
          ),
        })}
      </p>
      <p>{t("inbox", { count })}</p>
      <button type="button" onClick={() => setCount((value) => value + 1)}>
        {t("actions.add")}
      </button>
      <button type="button" onClick={() => setCount(0)}>
        {t("actions.clear")}
      </button>
    </section>
  );
}
```

```tsx
// src/routes/$locale/checkout.tsx
import { createFileRoute } from "@tanstack/react-router";
import { i18n, useTranslations } from "../../i18n";
import { seoHead } from "../../i18n/seo";

export const Route = createFileRoute("/$locale/checkout")({
  head: ({ match }) => {
    const locale = match.context.locale;
    const { t } = i18n.forLocale(locale);
    const seo = seoHead(locale, "/checkout");
    return {
      meta: [{ title: t("checkout.title") }, ...seo.meta],
      links: seo.links,
    };
  },
  component: Checkout,
});

function Checkout() {
  const t = useTranslations("checkout");
  return (
    <section>
      <h1>{t("title")}</h1>
      <p>{t("summary.items", { count: 3 })}</p>
      <p>{t("summary.total", { amount: 59.9 })}</p>
      <h2>{t("payment.title")}</h2>
      <label>
        {t("payment.card.label")}
        <input />
      </label>
      <p role="alert">{t("payment.card.errors.expired", { days: 3 })}</p>
      <p>{t("payment.card.errors.required")}</p>
      <button type="button">{t("payment.card.submit")}</button>
    </section>
  );
}
```

`head` runs on the server and the client; `i18n.forLocale(locale).t` translates the title in the route's locale.

## 5. Links and the locale switcher

```tsx
// src/components/locale-switcher.tsx
import { Link } from "@tanstack/react-router";
import { i18n, useLocale, useTranslations } from "../i18n";

const ONE_YEAR = 31_536_000;

/** Same page, other locale: `to="."` keeps the route and `params` swaps only `locale`. */
export function LocaleSwitcher() {
  const t = useTranslations("common");
  const [current] = useLocale();
  return (
    <nav aria-label={t("language.label")}>
      {i18n.locales.map((locale) => (
        <Link
          key={locale}
          to="."
          params={(previous) => ({ ...previous, locale })}
          hrefLang={locale}
          aria-current={locale === current ? "true" : undefined}
          onClick={() => {
            document.cookie = `locale=${locale}; path=/; max-age=${ONE_YEAR}; samesite=lax`;
          }}
        >
          {t(`language.${locale}`)}
        </Link>
      ))}
    </nav>
  );
}
```

`<Link to=".">` keeps the current route and `params` swaps only `locale`. Typed routes still apply: `to="/$locale/checkout"` requires `params={{ locale }}`. The cookie is written on click so the next visit to `/` lands in the chosen language.

## 6. SEO and `<html>`

```ts
// src/i18n/seo.ts
import { defineLocalizedRoutes, getSeoMetadata } from "@typedintl/core/seo";
import { i18n, type Locale } from "./index";

export const SITE_ORIGIN = "http://localhost:3000";

/** The route table behind canonical URLs and hreflang. Keys are typed. */
export const routes = defineLocalizedRoutes({
  locales: i18n.locales,
  defaultLocale: i18n.defaultLocale,
  prefixMode: "always",
  pathnames: { "/": "/", "/checkout": "/checkout" },
});

/** `<head>` tags for one page: canonical, hreflang alternates (with x-default) and og:locale. */
export function seoHead(locale: Locale, pathname: "/" | "/checkout") {
  const seo = getSeoMetadata({ origin: SITE_ORIGIN, locale, pathname, routes });
  return {
    meta: [
      { property: "og:locale", content: seo.openGraph.locale },
      ...seo.openGraph.alternateLocale.map((content) => ({
        property: "og:locale:alternate",
        content,
      })),
    ],
    links: [
      { rel: "canonical", href: seo.canonical },
      ...seo.alternates.map((alternate) => ({
        rel: "alternate",
        hrefLang: alternate.hreflang,
        href: alternate.href,
      })),
    ],
  };
}
```

`head` runs with the loader data on the server and on the client, so the title is localized and the canonical and `hreflang` links are always present in the server HTML. The root route sets `<html lang dir>` with `getLocaleInfo`:

```tsx
// src/routes/__root.tsx
import {
  HeadContent,
  Outlet,
  Scripts,
  createRootRoute,
  useParams,
} from "@tanstack/react-router";
import type { ReactNode } from "react";
import { getLocaleInfo } from "@typedintl/core/seo";
import { i18n } from "../i18n";

export const Route = createRootRoute({
  head: () => ({
    meta: [
      { charSet: "utf-8" },
      { name: "viewport", content: "width=device-width, initial-scale=1" },
    ],
  }),
  component: () => (
    <RootDocument>
      <Outlet />
    </RootDocument>
  ),
});

function RootDocument({ children }: { children: ReactNode }) {
  const { locale } = useParams({ strict: false });
  const { lang, dir } = getLocaleInfo(
    i18n.isLocale(locale) ? locale : i18n.defaultLocale,
  );
  return (
    <html lang={lang} dir={dir}>
      <head>
        <HeadContent />
      </head>
      <body>
        {children}
        <Scripts />
      </body>
    </html>
  );
}
```

## Checks and CI

**`package.json`** (scripts)

```json
{
  "typecheck": "tsc --noEmit",
  "i18n:check": "typedintl check",
  "check": "pnpm typecheck && pnpm i18n:check"
}
```

Commit `src/routeTree.gen.ts` (generated by the Vite plugin) so `tsc` works on a fresh checkout. Run `check` and `vite build` in CI.

## SSR and hydration notes

- The locale always comes from the URL, never from `navigator`.
- Never call `i18n.intl.setLocale` on the server. Pass `locale` to `<IntlProvider>` and use `forLocale` outside React.
- With lazy locales, load the catalog before the render on the server and before hydration in the browser, or `t()` falls back to the default locale and the text differs from the server HTML.
- With [split namespaces](Split-Namespaces-Reference) (one chunk per namespace, for large catalogs), create a namespace set per request in `getRouter()`, pass it to `<IntlProvider namespaceSet>`, and call [`setupNamespaceHydration(router, { i18n, namespaces })`](Split-Namespaces-Reference#tanstack-start-setupnamespacehydrationrouter-options): Start serializes the router state before it renders, and this also sends the namespaces the render used.
- Pass `now` to `<IntlProvider>` if you use `useNow()`.
- Dates in messages (`{d, date}`) use the host's time zone, which differs between the server and the browser. Set `timeZone` on `defineI18n` or pass `<IntlProvider timeZone>` with the same IANA zone on both sides.

## Testing

- Unit-test with `i18n.forLocale("de").t`.
- Smoke test: `curl -si -H "Accept-Language: de" localhost:3000/` answers `307` to `/de`, and `curl -s localhost:3000/de/checkout` contains German text, a localized `<title>` and the `hreflang` links.

## Common pitfalls

- **Shared state across requests.** Calling `setLocale` on the shared instance during a server render leaks one visitor's locale into another's response. Use the `locale` prop.
- **Redirects from `beforeLoad` in `/`.** Use `throw redirect(...)`, and detect through the middleware, not `window`.
- **Missing `Vary`.** Responses that depend on `Accept-Language` or the cookie need `Vary: Accept-Language, Cookie` (the middleware sets it when it negotiated the locale).
- **A server function answers in the wrong language.** Its URL names no locale, so without `localeFunctionMiddleware(i18n)` in `functionMiddleware` it runs in the cookie's or `Accept-Language`'s locale rather than the page's.

## Preload namespace chunks with the page

For split catalogs, use `typedintl()` from `@typedintl/cli/vite` and return `{ links: namespacePreloadLinks(match.context.namespaces) }` from the root route's `head`. Import the helper from `@typedintl/core/split/chunks`. The route loaders must preload the page's namespaces first. See [preload hints](Split-Namespaces-Reference#preload-hints) and the [working app](https://github.com/Kentakoong/typedintl/tree/main/examples/tanstack-start).
