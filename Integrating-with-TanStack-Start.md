Server-side rendering with TanStack Start (React) and typedintl: the locale lives in the URL (`/$locale/...`), the server detects it for a path that names none and redirects there, each page loads only the namespaces it reads, and the browser hydrates with the same locale and words the server rendered with.

This guide follows [`examples/tanstack-start`](https://github.com/Kentakoong/typedintl/tree/main/examples/tanstack-start), which is type-checked, passes `typedintl check`, and is built and tested in CI, trimmed to the i18n parts. The i18n setup is `typedintl.config.ts`, `vite.config.ts`, the `imports` entry in `package.json`, `src/i18n/index.ts`, `src/start.ts`, `src/router.tsx` and the locale layout `src/routes/$locale/route.tsx`. It uses `@tanstack/react-start` and `@tanstack/react-router` 1.x with Vite. Run it with `pnpm --filter @typedintl-examples/tanstack-start dev`.

## Prerequisites

- `@tanstack/react-start`, `@tanstack/react-router`, React 19, Vite, TypeScript 5.4 or newer.
- `pnpm add @typedintl/core` and `pnpm add -D @typedintl/cli`.

## File layout

```text
typedintl.config.ts        locales, syntax, catalog pattern (the CLI reads it too)
vite.config.ts             typedintl() before tanstackStart() and react()
package.json               "imports": { "#locales/*": "./src/i18n/locales/en/*.ts" }
src/
  start.ts                 localeMiddleware(i18n, { redirect: true }): detection, redirects,
                           runWithLocale, Vary; localeFunctionMiddleware(i18n): server
                           functions run in the page's locale
  server-fns.ts            a server function that answers in the page's locale
  router.tsx               getRouter(): a namespace set per request, setupNamespaceHydration
  i18n/
    index.ts               defineI18n({ config, syntax, load: namespaces() }): the ONE instance
    seo.ts                 localized route table and <head> tags
    locales/en/<namespace>.ts   export default defineMessages({ ... }): types every t()
    locales/de/<namespace>.ts   export default { ... } satisfies TranslationOf<typeof ns>
  routes/
    __root.tsx             <html lang dir>
    $locale/route.tsx      validates the locale, mounts <IntlProvider locale namespaceSet>,
                           renders the preload hints
    $locale/index.tsx, $locale/checkout.tsx
```

**Why one module per namespace.** A namespace is its catalog module: the main language's file (`en`) types the keys and ICU parameters of every `t()` call, the other languages' files are plain words checked against it, and a page loads only the namespaces its code imports. Catalogs are TypeScript or JavaScript modules; `typedintl migrate` turns JSON or other libraries' files into them.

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
  // The shop's name reads the same in every locale: `untranslated` skips it.
  rules: { untranslated: ["warning", { allow: ["Typed Shop"] }] },
  exclude: ["**/node_modules/**", "**/dist/**", "src/routeTree.gen.ts"],
});
```

```ts
// vite.config.ts
import { tanstackStart } from "@tanstack/react-start/plugin/vite";
import { typedintl } from "@typedintl/cli/vite";
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

export default defineConfig({
  server: { port: 3000 },
  // `typedintl()` turns each namespace import into a handle that loads the words of the page's
  // locale, writes them into files the browser fetches, loads what a route's `head` and `loader`
  // read before they run, and precompiles the ICU messages, so the bundles ship no parser.
  // `tanstackStart()` must come before `react()`.
  plugins: [typedintl(), tanstackStart(), react()],
});
```

```ts
// src/i18n/index.ts
import { namespaces } from "@typedintl/core/namespace";
import { defineI18n, type LocaleOf } from "@typedintl/core/providers/react";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import config from "../../typedintl.config";

// One instance for the server and the browser. `<IntlProvider locale>` renders a request in its
// own locale without touching the shared instance, so concurrent requests never mix languages.
// No catalog here: a namespace is its catalog module, and `useTranslations(checkout)` is typed
// from its import.
export const i18n = defineI18n({ config, syntax: icuSyntax, load: namespaces() });
export const { IntlProvider, useTranslations, useLocale } = i18n;
export type Locale = LocaleOf<typeof i18n>;
```

Code imports a namespace by a name with no language, through one `imports` entry in `package.json`:

```json
{
  "imports": {
    "#locales/*": "./src/i18n/locales/en/*.ts"
  }
}
```

On the server one instance is shared by concurrent requests, but nothing mutates it: `<IntlProvider locale>` renders a request in its own locale from the first render, and `i18n.forLocale(locale)` gives an immutable view for code outside React, such as `head` and `loader`. The `setLocale` call inside the provider runs in an effect, so it only happens in the browser.

**Words out of the server's code.** By default a Node build keeps the words in the server bundle as code, and a Cloudflare Workers build (`@cloudflare/vite-plugin` with an `ASSETS` binding) reads the files the browser fetches. To make a Node server read those files too, pass `typedintl({ serverWords: "client" })` and add a server entry that says where the client build is:

```ts
// src/server.ts
import handler, { createServerEntry } from "@tanstack/react-start/server-entry";
import { readWordsWith, wordsFromDirectory } from "@typedintl/core/namespace";

// `dist/client`, beside `dist/server/server.js`. `vite dev` loads the language files.
readWordsWith(wordsFromDirectory(new URL("../client/", import.meta.url)));

export default createServerEntry({ fetch: (request) => handler.fetch(request) });
```

## 2. Namespaces

The main language's file wraps its words in `defineMessages`; keys and ICU parameters are inferred from it:

```ts
// src/i18n/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({
  stock: {
    check: "Check stock",
    left: "Only {count, plural, one {# card reader} other {# card readers}} left.",
  },
  title: "Checkout",
  delivery: "Ships in {days, plural, one {# day} other {# days}}.",
  summary: {
    items: "{count, plural, one {# item} other {# items}} in your cart",
    total: "Total: {amount, number}",
  },
  payment: {
    title: "Payment",
    card: {
      label: "Card number",
      submit: "Pay now",
      errors: {
        required: "Enter your card number.",
        expired: "This card expired {days, plural, one {# day} other {# days}} ago.",
      },
    },
  },
});
```

Every other language's file exports plain words, checked against the main language's shape:

```ts
// src/i18n/locales/de/checkout.ts
import type { TranslationOf } from "@typedintl/core";
import type checkout from "#locales/checkout";

export default {
  stock: {
    check: "Lagerbestand prüfen",
    left: "Nur noch {count, plural, one {# Kartenleser} other {# Kartenleser}} übrig.",
  },
  title: "Kasse",
  delivery: "Versand in {days, plural, one {# Tag} other {# Tagen}}.",
  summary: {
    items: "{count, plural, one {# Artikel} other {# Artikel}} im Warenkorb",
    total: "Summe: {amount, number}",
  },
  payment: {
    title: "Zahlung",
    card: {
      label: "Kartennummer",
      submit: "Jetzt bezahlen",
      errors: {
        required: "Gib deine Kartennummer ein.",
        expired: "Diese Karte ist vor {days, plural, one {# Tag} other {# Tagen}} abgelaufen.",
      },
    },
  },
} satisfies TranslationOf<typeof checkout>;
```

The example has three namespaces: `common` (the shop's name, the nav and the language names), `home` and `checkout`. A component reads one with `useTranslations(checkout)` after `import checkout from "#locales/checkout"`; the import is a handle, not the words, and the Vite plugin loads the words of the page's locale for it. A missing key in `de` is a type error in its file and a `typedintl check` error. See the [Namespaces reference](Split-Namespaces-Reference) for the full API.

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

// `localeMiddleware` detects the locale (path, `locale` cookie, Accept-Language), keeps it
// available through `getRequestLocale()` and adds `Vary` when it had to negotiate. With
// `redirect`, a page whose path names no locale (`/`, `/checkout`) is sent to the detected one's
// (`/de/checkout`); files (the built assets) are left alone. `basePath` is the build's `base`, so
// the locale is the segment after it. `localeFunctionMiddleware` makes server functions called
// from the browser send the locale the page shows, so they run in it.
export const startInstance = createStart(() => ({
  requestMiddleware: [
    localeMiddleware(i18n, { redirect: true, basePath: import.meta.env.BASE_URL }),
  ],
  functionMiddleware: [localeFunctionMiddleware(i18n)],
}));
```

`localeMiddleware(i18n, options)` takes the locale from the first path segment after `basePath` (an exact locale, so `/de/...` but not `/design`), then the `locale` cookie, then `Accept-Language`, then the default, and runs the request inside `runWithLocale`. A locale named by the path needs no `Vary`; a negotiated one gets `Vary: Accept-Language, Cookie`. Its routing options:

- `redirect: true`: a `GET` or `HEAD` page request whose path does not name its locale exactly is redirected to the URL that does, keeping the query. A redirect that depends on the cookie or `Accept-Language` is a `307` with `Cache-Control: no-store`; one that only fixes the case of the locale segment (`/DE/checkout`) is a `308`. Files (a path ending in a static file's extension, or `/.well-known/...`) and server function calls are never redirected, so no `src/routes/index.tsx` is needed for `/`.
- `ignoredPaths`: prefixes routing leaves alone (`["/api"]`).
- `trailingSlash`: whether redirect URLs end with a slash.
- `preferred`: a function of the request that returns the user's own choice, such as an account's language. It wins over the path, the cookie and `Accept-Language`.
- `cookie`: the locale cookie's name (`"locale"` by default; `false` ignores cookies). `path`: whether the first path segment is read (on by default, and always with `redirect`).

When the account's language is only known once the app's own request step has read the session, use `localeStep(i18n, options)` from the same module instead: it takes the same options plus a per-call `preferred`, returns the locale, its source and the redirect (handed back, not thrown, so the app can add cookies or pick another target), and `run(next)` runs the rest of the request in that locale. See [Locale Detection and Routing](Locale-Detection-and-Routing) for detection in general.

A server function called from the browser is a request to a URL without a locale, so on its own it would run in the cookie's or `Accept-Language`'s locale, not the one the page shows. `localeFunctionMiddleware(i18n)` adds the page's locale (`i18n.intl.getLocale()`) to those calls in the `x-typedintl-locale` header (exported as `LOCALE_HEADER`), and `localeMiddleware` uses it for requests Start marks as server function calls when it is exactly one of the configured locales (their responses vary on that header too). Calls made during server rendering already run in the page request's locale and send nothing.

A server function that answers in words loads its namespace in that locale:

```ts
// src/server-fns.ts
import { createServerFn } from "@tanstack/react-start";
import { getRequestLocale } from "@typedintl/core/server";
import checkout from "#locales/checkout";
import { i18n } from "./i18n";

/** Loads `checkout` in the locale the page shows and translates on the server. */
export const getStockNote = createServerFn({ method: "GET" }).handler(async () => {
  const locale = getRequestLocale(i18n.locales) ?? i18n.defaultLocale;
  const t = await i18n.forLocale(locale).loadNamespace(checkout);
  return t("stock.left", { count: 2 });
});
```

## 4. The locale layout

Start calls `getRouter()` once per server request and once in the browser. It creates the request's namespace set and wires it into hydration:

```tsx
// src/router.tsx
import { createRouter } from "@tanstack/react-router";
import { createNamespaceSet, type NamespaceSet } from "@typedintl/core/namespace";
import { setupNamespaceHydration } from "@typedintl/core/providers/tanstack-start";
import { i18n, type Locale } from "./i18n";
import { routeTree } from "./routeTree.gen";

export function getRouter() {
  // The namespaces this request's components render, recorded as they run: nothing lists them.
  const namespaces = createNamespaceSet(i18n);
  const router = createRouter({ routeTree, context: { namespaces }, scrollRestoration: true });
  // Sends them with the page and loads them in the browser before it hydrates. `locale: true`
  // sends the request's locale too, and the browser's `i18n.intl` switches to it first.
  setupNamespaceHydration(router, { i18n, namespaces, locale: true });
  return router;
}

/** What every route's `context` holds. */
export interface RouterContext {
  readonly namespaces: NamespaceSet<Locale>;
}

declare module "@tanstack/react-router" {
  interface Register {
    router: ReturnType<typeof getRouter>;
  }
}
```

```tsx
// src/routes/$locale/route.tsx
import { Outlet, createFileRoute, notFound, useRouter } from "@tanstack/react-router";
import { namespacePreloadLinks } from "@typedintl/core/namespace/chunks";
import { routeChunks } from "@typedintl/core/providers/tanstack-start";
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
  const { locale, namespaces } = Route.useRouteContext();
  // Each `useTranslations(ns)` below records its namespace on this request's set.
  return (
    <IntlProvider locale={locale} namespaceSet={namespaces}>
      <header>
        <Nav />
        <LocaleSwitcher />
      </header>
      <main>
        <Outlet />
      </main>
      {/* After the page, so the set holds what it read. React 19 hoists each link into the
          streamed <head>. In the browser the chunk map is a stub: nothing renders. */}
      <NamespaceLinks />
    </IntlProvider>
  );
}

function NamespaceLinks() {
  const { locale, namespaces } = Route.useRouteContext();
  const code = routeChunks(useRouter());
  return namespacePreloadLinks(namespaces, { code, locale }).map((link) => (
    <link key={link.href} {...link} />
  ));
}
```

- `beforeLoad` narrows `params.locale` with `i18n.isLocale` or throws `notFound()`, and puts `locale` in the route context for every child.
- `<IntlProvider locale={locale} namespaceSet={namespaces}>` renders the server and the browser from the URL's locale, records each namespace the page reads, and `setupNamespaceHydration` loads the same ones in the browser before it hydrates, so there is **no hydration mismatch**. A `de` page downloads only `de` words when `de` is complete (`typedintl check`), so the `en` fallback never loads in the browser.
- `<NamespaceLinks />` is covered in [Preload namespace chunks with the page](#preload-namespace-chunks-with-the-page).

No route lists or preloads its namespaces. A route's `head` and `loader` read words outside React with `i18n.forLocale(locale).t.scope(ns)`; the Vite plugin follows the route's imports and loads the namespaces that code reaches before it runs, in the route's `$locale`, on the server (sent with the page) and on each navigation:

```tsx
// src/routes/$locale/index.tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import home from "#locales/home";
import { i18n, useTranslations } from "../../i18n";
import { seoHead } from "../../i18n/seo";

export const Route = createFileRoute("/$locale/")({
  // `head` runs on the server and the client: `forLocale` is the instance fixed to that locale.
  head: ({ match }) => {
    const locale = match.context.locale;
    const t = i18n.forLocale(locale).t.scope(home);
    return {
      meta: [{ title: t("title", { name: "Ada" }) }, ...seoHead(locale, "/").meta],
      links: seoHead(locale, "/").links,
    };
  },
  component: Home,
});

function Home() {
  const t = useTranslations(home);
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
import { useState } from "react";
import checkout from "#locales/checkout";
import { i18n, useTranslations } from "../../i18n";
import { seoHead } from "../../i18n/seo";
import { getStockNote } from "../../server-fns";

export const Route = createFileRoute("/$locale/checkout")({
  // The loader and the head read the page's words outside React; the route loads them first.
  loader: ({ context }) => ({
    delivery: i18n.forLocale(context.locale).t.scope(checkout)("delivery", { days: 2 }),
  }),
  head: ({ match }) => {
    const locale = match.context.locale;
    const t = i18n.forLocale(locale).t.scope(checkout);
    const seo = seoHead(locale, "/checkout");
    return { meta: [{ title: t("title") }, ...seo.meta], links: seo.links };
  },
  component: Checkout,
});

function Checkout() {
  const t = useTranslations(checkout);
  const { delivery } = Route.useLoaderData();
  const [stock, setStock] = useState<string | null>(null);
  return (
    <section>
      <h1>{t("title")}</h1>
      <p>{t("summary.items", { count: 3 })}</p>
      <p>{t("summary.total", { amount: 59.9 })}</p>
      <p>{delivery}</p>
      <h2>{t("payment.title")}</h2>
      <label>
        {t("payment.card.label")}
        <input />
      </label>
      <p role="alert">{t("payment.card.errors.expired", { days: 3 })}</p>
      <p>{t("payment.card.errors.required")}</p>
      <button type="button">{t("payment.card.submit")}</button>
      {/* Words from a server function, in the page's locale. */}
      <button type="button" onClick={() => void getStockNote().then(setStock)}>
        {t("stock.check")}
      </button>
      {stock === null ? null : <p role="status">{stock}</p>}
    </section>
  );
}
```

In the browser a route's `beforeLoad` starts the words its components use, in the route's locale, and the page renders once they are here, as the router waits for the component's code: a client navigation shows no fallback while words load. A namespace behind a dynamic `import()` is not waited for.

## 5. Links and the locale switcher

```tsx
// src/components/locale-switcher.tsx
import { Link } from "@tanstack/react-router";
import common from "#locales/common";
import { i18n, useLocale, useTranslations } from "../i18n";

const ONE_YEAR = 31_536_000;

/** Same page, other locale: `to="."` keeps the route and `params` swaps only `locale`. */
export function LocaleSwitcher() {
  const t = useTranslations(common);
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

`<Link to=".">` keeps the current route and `params` swaps only `locale`. Typed routes still apply: `to="/$locale/checkout"` requires `params={{ locale }}`. The cookie is written on click so the next visit to a path without a locale lands in the chosen language. `serializeLocaleCookie(locale, options)` from `@typedintl/core` builds the same cookie with the attributes the server uses (`domain`, `secure`, `sameSite`).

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

`head` runs on the server and on the client, so the title is localized and the canonical and `hreflang` links are always present in the server HTML. `og:locale` is Open Graph's `language_TERRITORY` form (`de` is `de_DE`). The root route sets `<html lang dir>` with `getLocaleInfo`, and types the router context:

```tsx
// src/routes/__root.tsx
import {
  HeadContent,
  Outlet,
  Scripts,
  createRootRouteWithContext,
  useParams,
} from "@tanstack/react-router";
import { getLocaleInfo } from "@typedintl/core/seo";
import type { ReactNode } from "react";
import { i18n } from "../i18n";
import type { RouterContext } from "../router";

export const Route = createRootRouteWithContext<RouterContext>()({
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
  const { lang, dir } = getLocaleInfo(i18n.isLocale(locale) ? locale : i18n.defaultLocale);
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

Commit `src/routeTree.gen.ts` (generated by the TanStack Vite plugin) so `tsc` works on a fresh checkout. Run `check` and `vite build` in CI: the build also fails on an invalid ICU message, at its `file:line:column`.

## SSR and hydration notes

- The locale always comes from the URL, never from `navigator`.
- Never call `i18n.intl.setLocale` on the server. Pass `locale` to `<IntlProvider>` and use `forLocale` outside React.
- Words load per namespace. The namespace set in `getRouter()`, `<IntlProvider namespaceSet>` and `setupNamespaceHydration` send the server render's namespaces with the page, so the browser has them before it hydrates and renders the same text.
- Outside a route's own code (`head`, `loader`, `beforeLoad`), load explicitly: a server handler or a script calls `await i18n.forLocale(locale).loadNamespace(ns)`.
- Pass `now` to `<IntlProvider>` if you use `useNow()`.
- Dates in messages (`{d, date}`) use the host's time zone, which differs between the server and the browser. Set `timeZone` on `defineI18n` or pass `<IntlProvider timeZone>` with the same IANA zone on both sides.

## Testing

- In Vitest with the Vite plugin, each route module loads its namespaces in every locale as it is imported, so a test can call a route's `head()` or `loader()` directly. Outside routes, `await i18n.forLocale("de").loadNamespace(checkout)` gives a `t` for that namespace.
- Smoke test: `curl -si -H "Accept-Language: de" localhost:3000/` answers `307` to the German URL, and `curl -s localhost:3000/de/checkout` contains German text, a localized `<title>`, the `hreflang` links and a `<link rel="preload" as="fetch">` per words file.

## Common pitfalls

- **Shared state across requests.** Calling `setLocale` on the shared instance during a server render leaks one visitor's locale into another's response. Use the `locale` prop.
- **Redirecting in a route.** Let `localeMiddleware(i18n, { redirect: true })` send a path without a locale to the detected one on the server; detect through the middleware, not `window`.
- **A wrong `basePath`.** An app served under a path (`base: "/app/"`) passes `basePath: import.meta.env.BASE_URL`, or the locale is read from the wrong segment.
- **Missing `Vary`.** Responses that depend on `Accept-Language` or the cookie need `Vary: Accept-Language, Cookie` (the middleware sets it when it negotiated the locale).
- **A server function answers in the wrong language.** Its URL names no locale, so without `localeFunctionMiddleware(i18n)` in `functionMiddleware` it runs in the cookie's or `Accept-Language`'s locale rather than the page's.

## Preload namespace chunks with the page

The locale layout renders `<NamespaceLinks />` after the page: `namespacePreloadLinks(namespaces, { code: routeChunks(useRouter()), locale })` (from `@typedintl/core/namespace/chunks` and `@typedintl/core/providers/tanstack-start`) returns one `<link rel="preload" as="fetch">` per words file the page uses, in its locale, and React 19 hoists them into the streamed `<head>`, so the browser requests the words with the page instead of after the entry script runs. Rendering after the page means the set already holds what it read; `code` adds the words of the matched routes' components, which covers the first request of a cold server, whose render has not recorded a component still waiting for its words. The `typedintl()` plugin hands the chunk map to the server build; in the browser bundle the import is a stub that returns no links. See the [working app](https://github.com/Kentakoong/typedintl/tree/main/examples/tanstack-start).
