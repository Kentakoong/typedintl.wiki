A complete, working setup for the App Router on Next.js 16: a `[locale]` segment, localized and typed routes, locale detection with a cookie, static rendering, SEO metadata, and Server and Client Components that share one catalog.

The code below is copied from [`examples/nextjs-app-router`](https://github.com/Kentakoong/typedintl/tree/main/examples/nextjs-app-router), which is the source of truth: it is type-checked, passes `typedintl check` and is built in CI with both Turbopack and webpack. Clone the repository and run it with `pnpm --filter @typedintl-examples/nextjs-app-router dev`.

## Prerequisites

- Next.js 14, 15 or 16 with the App Router, React 18 or 19, TypeScript 5.4 or newer.
- `pnpm add @typedintl/core` and `pnpm add -D @typedintl/cli`.

## File layout

```text
src/
  proxy.ts                 createProxy(i18n, { routes }) (Next 16; `middleware.ts` before)
  i18n/
    index.ts               the ONE module: defineI18n + createNextIntl (server and client)
    locales/<locale>/index.ts      barrel of the locale's namespaces
    locales/<locale>/<namespace>.ts
  app/
    [locale]/layout.tsx    <html lang dir>, generateStaticParams, setRequestLocale, getMessages
    [locale]/providers.tsx client wrapper around <IntlProvider messages>
    [locale]/page.tsx, checkout/page.tsx, products/[id]/page.tsx
    sitemap.ts             getSitemapEntries, returned as MetadataRoute.Sitemap
    api/greet/route.ts     route handler with runWithLocale
  components/              Client Components using useTranslations
typedintl.config.ts        locales, syntax, catalog pattern (read by the app, the CLI and withTypedintl)
next.config.ts             withTypedintl(): ICU precompiled per catalog, no parser in the client
scripts/assert-no-icu-parser.mjs
```

**Why `.ts` catalogs, one file per namespace.** TypeScript infers keys and ICU parameters from `as const` objects, which JSON imports cannot give you. One file per feature (`common`, `home`, `checkout`, `product`) keeps diffs small and lets the CLI derive the namespace from the path. `common` holds what every page shares, the other files belong to one feature each.

## 1. Write the catalogs

The default locale is the source of truth. Other locales are annotated with `LocaleShape<typeof en>`, so a missing or extra key is a compile error. Nesting is free up to 8 levels (`checkout.payment.card.errors.expired` is 5 deep).

```ts
// src/i18n/locales/en/checkout.ts
// Nested keys stay readable up to the type-level depth limit of 8 segments:
// `checkout.payment.card.errors.expired` is 5 deep.
export const checkout = {
  title: "Checkout",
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
        expired:
          "This card expired {days, plural, one {# day} other {# days}} ago.",
      },
    },
  },
} as const;
```

```ts
// src/i18n/locales/de/checkout.ts
import type { LocaleShape } from "@typedintl/core";
import type { checkout as enCheckout } from "../en/checkout";

export const checkout: LocaleShape<typeof enCheckout> = {
  title: "Kasse",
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
        expired:
          "Diese Karte ist vor {days, plural, one {# Tag} other {# Tagen}} abgelaufen.",
      },
    },
  },
};
```

Each locale folder has a barrel that re-exports its namespaces:

```ts
// src/i18n/locales/en/index.ts
export { checkout } from "./checkout";
export { common } from "./common";
export { home } from "./home";
export { product } from "./product";
```

## 2. Create the instance once

```ts
// src/i18n/index.ts
import NextLink from "next/link";
import { defineI18n, type LocaleOf } from "@typedintl/core";
import { createNextIntl } from "@typedintl/core/providers/next";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import config from "../../typedintl.config";
import * as en from "./locales/en";

// Locales, catalogs and syntax, shared with the CLI through `typedintl.config.ts`. German is
// loaded on demand: the client bundle carries only English, and the layout hands Client
// Components the German messages they need (`getMessages`).
export const i18n = defineI18n({
  config,
  messages: en,
  load: { de: () => import("./locales/de") },
  syntax: icuSyntax,
});

/**
 * The single place that creates the Next.js integration. The same module is imported by Server
 * Components (it resolves to the server build through the `react-server` export condition) and by
 * Client Components (client build), and both return the same shape.
 */
export const {
  routes,
  getTranslations,
  getLocale,
  getMessages,
  setRequestLocale,
  IntlProvider,
  useTranslations,
  useLocale,
  Link,
  usePathname: useLocalizedPathname,
  getPathname,
} = createNextIntl(i18n, {
  // "always": every URL names its locale (`/en/checkout`, `/de/kasse`). There is no unprefixed
  // default-locale URL for a cookie to fight with, and every page has one canonical URL.
  prefixMode: "always",
  // Typed routes: only these keys are accepted by `Link`, `getPathname` and `getSeoMetadata`.
  pathnames: {
    "/": "/",
    "/checkout": { en: "/checkout", de: "/kasse" },
    "/products/[id]": { en: "/products/[id]", de: "/produkte/[id]" },
  },
  navigation: { Link: NextLink },
});

export type Locale = LocaleOf<typeof i18n>;

export const SITE_ORIGIN =
  process.env["NEXT_PUBLIC_SITE_ORIGIN"] ?? "http://localhost:3000";
```

`defineI18n` takes the locales and the syntax from `typedintl.config.ts` (the file the CLI reads) and types every key from the `en` barrel; the German module that `load` imports is checked against it. `createNextIntl(i18n, options)` reuses its catalogs, loaders, syntax and `timeZone` and adds the routing: `prefixMode`, `pathnames` (or a prebuilt `routes`), `navigation` and, on the server, `getRootParamLocale` / `resolveLocale`. Turbopack has no `import.meta.glob`, so loaders are a map here; `load: { de }` with a static `import * as de` bundles German instead. The config form, `createNextIntl({ defaultLocale, locales: { en, de }, syntax, ... })`, works too.

**Lazy locales.** The server loads German once per process when a request needs it. The client instance only has the bundled English, so the layout passes Client Components the German messages with `getMessages()` ([step 4](#4-layout-and-provider)).

**Dates.** Set `timeZone` (an IANA zone such as `"Europe/Berlin"`) on `defineI18n` or in the `createNextIntl` options when messages format dates (`{d, date}`): the server and the browser then render the same text, and hydration matches.

Both Server and Client Components import this module. The package resolves `@typedintl/core/providers/next` to a server build in the `react-server` graph and to a client build everywhere else, and both return the same shape.

`prefixMode: "always"` gives every page exactly one URL per locale (`/en/checkout`, `/de/kasse`). With `"as-needed"` the unprefixed URL belongs to the default locale, and the proxy sends a visitor whose cookie or `Accept-Language` names another locale from `/` to `/de`; a link that switches back to the default locale goes through `/en/...` so the proxy can update the cookie first. Pick `"as-needed"` if you want the default locale to own `/`.

`pathnames` is the typed route table: `getSeoMetadata`, `routes.withLocale` and `getPathname` only accept its keys and require the params of dynamic segments. `Link` takes a plain string for `href`, so keep your links to keys of this table.

## 3. Detect the locale in the proxy

```ts
// src/proxy.ts
import { createProxy } from "@typedintl/core/providers/next/proxy";
import { i18n, routes } from "./i18n";

// Next.js 16 calls this file `proxy.ts` (`middleware.ts` before). It rewrites `/de/kasse` to the
// `[locale]/checkout` route, and remembers the locale a URL names in the `locale` cookie. `/` and
// `/checkout` name no locale: it detects one (cookie, then Accept-Language), redirects to the
// localized URL and adds `Vary`.
export const proxy = createProxy(i18n, { routes });

export const config = {
  // Everything except API routes, Next internals and files with an extension.
  matcher: ["/((?!api|_next|.*\\..*).*)"],
};
```

`createProxy` from `@typedintl/core/providers/next/proxy` builds the whole proxy from the route table, in every prefix mode. Its options are `routes` (required), `cookie` (a name, or [`SetLocaleCookieOptions`](Server-Reference#setlocalecookieoptions) such as `{ name: "locale", domain: ".example.com", maxAge }`; `false` disables it) and `localeDetection` (`false` serves URLs without a locale in the default locale). Its behavior:

- A URL that names its locale (`/de/kasse`) is rewritten to the internal route. `/de/kasse` becomes `/de/checkout`, because there is no `app/[locale]/kasse` folder. Passing such a URL through unchanged would 404. If the `locale` cookie holds another locale, the response sets it to `de`, so a visitor who follows a German link keeps German.
- The internal slug under a locale (`/de/checkout`) is redirected with a 308 to its public URL (`/de/kasse`), so a page has one canonical URL. `/de/kasse` is already public, so it is rewritten and there is no loop.
- Any other URL names no locale, so the locale is detected: the `locale` cookie, then `Accept-Language`, then `defaultLocale`. The visitor is redirected with a 307 to the URL for that locale: `/checkout` with `Accept-Language: de` becomes `/de/kasse`, and a visitor with a `locale=de` cookie who opens `/` lands on `/de`.
- Only responses that depended on detection get `Vary: Accept-Language, Cookie`, so shared caches never serve one visitor's language to another, while pages whose URL names the locale stay cacheable.

The `basePath` of `next.config.ts` is kept on every URL the proxy builds. One domain per locale is not supported. The [reference](Next.js-Reference#createproxyi18n-options) has the status codes for each prefix mode.

## 4. Layout and provider

```tsx
// src/app/[locale]/layout.tsx
import { notFound } from "next/navigation";
import type { ReactNode } from "react";
import { getLocaleInfo } from "@typedintl/core/seo";
import { LocaleSwitcher } from "../../components/locale-switcher";
import {
  Link,
  getMessages,
  getTranslations,
  routes,
  setRequestLocale,
} from "../../i18n";
import { Providers } from "./providers";

// Pre-render every locale at build time. Combined with `setRequestLocale` below, pages
// stay static: nothing reads headers or cookies.
export function generateStaticParams() {
  return routes.locales.map((locale) => ({ locale }));
}

export default async function LocaleLayout({
  children,
  params,
}: {
  children: ReactNode;
  params: Promise<{ locale: string }>;
}) {
  const { locale: raw } = await params;
  // `params.locale` is an arbitrary string: narrow it to a configured locale.
  const locale = routes.locales.find((candidate) => candidate === raw);
  if (locale === undefined) notFound();

  // Pin the locale for this request so every Server Component below can call
  // `getTranslations()` without a `params` prop.
  setRequestLocale(locale);
  const t = await getTranslations("common");
  const { lang, dir } = getLocaleInfo(locale);

  return (
    <html lang={lang} dir={dir}>
      <body>
        {/* Only the namespaces Client Components use; nothing for the bundled English. */}
        <Providers
          messages={await getMessages({
            namespaces: ["common", "home", "checkout"],
          })}
        >
          <header>
            <strong>{t("appName")}</strong>
            <nav>
              <Link href="/">{t("nav.home")}</Link>
              <Link href="/checkout">{t("nav.checkout")}</Link>
              <Link href="/products/[id]" params={{ id: "42" }}>
                {t("nav.product")}
              </Link>
            </nav>
            <LocaleSwitcher />
          </header>
          <main>{children}</main>
        </Providers>
      </body>
    </html>
  );
}
```

```tsx
// src/app/[locale]/providers.tsx
"use client";

import type { ReactNode } from "react";
import type { ClientMessages } from "@typedintl/core/providers/next";
import { IntlProvider, type Locale } from "../../i18n";

/**
 * The server build of `IntlProvider` is a passthrough, so Client Components get their provider
 * from this thin client wrapper. `messages` (from `getMessages()` in the layout) carry the locale
 * of the URL and, for the lazily loaded German, its messages: server and client render the same
 * text, and hydration matches.
 */
export function Providers({
  messages,
  children,
}: {
  messages: ClientMessages<Locale>;
  children: ReactNode;
}) {
  return <IntlProvider messages={messages}>{children}</IntlProvider>;
}
```

`setRequestLocale(locale)` pins the locale for the request, so Server Components can call `getTranslations()` without a `params` prop and the pages stay statically rendered. It throws a `RangeError` for a locale the config does not list, so check `params.locale` first (call `notFound()` for others), as the layout above does. Call it in the layout and in every page (layouts and pages render independently). The server `IntlProvider` is a passthrough, which is why Client Components get theirs from a small client wrapper.

`getMessages()` returns the request locale's messages as plain data (`{ locale, catalog, icu? }`). For English, which the client bundles, the catalog is empty. For the lazily loaded German, it holds the namespaces listed in `namespaces` (all of them without it), and with `withTypedintl` their precompiled ICU in `icu`. The client `IntlProvider` takes its `locale` from them and, for a lazy locale, renders through an instance of its own seeded with those messages, so Client Components render German on the server and hydrate without fetching the catalog chunk. Do not call the client `setRequestLocale` to choose the server render's locale: during SSR it is a no-op, because the client instance is shared between requests.

## 5. Server Components and rich text

```tsx
// src/app/[locale]/page.tsx
import type { Metadata } from "next";
import { getSeoMetadata } from "@typedintl/core/seo";
import { Inbox } from "../../components/inbox";
import {
  SITE_ORIGIN,
  getLocale,
  getTranslations,
  routes,
  setRequestLocale,
} from "../../i18n";

type Props = { params: Promise<{ locale: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { locale: raw } = await params;
  const locale =
    routes.locales.find((candidate) => candidate === raw) ??
    routes.defaultLocale;
  setRequestLocale(locale);
  const t = await getTranslations("home");
  const seo = getSeoMetadata({
    origin: SITE_ORIGIN,
    locale,
    pathname: "/",
    routes,
  });
  return {
    title: t("title", { name: "Ada" }),
    description: t("subtitle"),
    // canonical + hreflang (`alternates.languages`, including `x-default`).
    alternates: { canonical: seo.canonical, languages: seo.languages },
    openGraph: {
      locale: seo.openGraph.locale,
      alternateLocale: seo.openGraph.alternateLocale,
    },
  };
}

export default async function HomePage({ params }: Props) {
  const { locale: raw } = await params;
  setRequestLocale(
    routes.locales.find((candidate) => candidate === raw) ??
      routes.defaultLocale,
  );
  const t = await getTranslations("home");
  const locale = await getLocale();
  return (
    <>
      <h1>{t("title", { name: "Ada" })}</h1>
      <p>{t("subtitle")}</p>
      {/* Rich text: each ICU tag needs a renderer, and the result is a ReactNode. */}
      <p>
        {t("terms", {
          link: (children) => (
            <a href={`/${locale}`} rel="noreferrer">
              {children}
            </a>
          ),
        })}
      </p>
      <Inbox />
    </>
  );
}
```

`getTranslations("home")` returns a `t` scoped to `home`, typed against the default catalog: a wrong key, a missing parameter or an unknown parameter is a type error. ICU plurals and rich-text tags work as on the client: each tag needs a renderer, and the result is a `ReactNode`.

## 6. Client Components

```tsx
// src/components/inbox.tsx
"use client";

import { useState } from "react";
import { useTranslations } from "../i18n";

/** A Client Component: `useTranslations` is typed against the default catalog, scoped to "home". */
export function Inbox() {
  const t = useTranslations("home");
  const [count, setCount] = useState(1);
  return (
    <section>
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
// src/components/locale-switcher.tsx
"use client";

import {
  Link,
  routes,
  useLocale,
  useLocalizedPathname,
  useTranslations,
} from "../i18n";

/**
 * `usePathname()` returns the pathname without the locale prefix, and `Link` localizes it again
 * for the target locale (so `/de/kasse` becomes `/en/checkout`).
 */
export function LocaleSwitcher() {
  const t = useTranslations("common");
  const [current] = useLocale();
  const pathname = useLocalizedPathname();
  return (
    <nav aria-label={t("language.label")}>
      {routes.locales.map((locale) => (
        <Link
          key={locale}
          href={pathname}
          locale={locale}
          hrefLang={locale}
          aria-current={locale === current ? "true" : undefined}
        >
          {t(`language.${locale}`)}
        </Link>
      ))}
    </nav>
  );
}
```

`useLocalizedPathname()` returns the pathname without the locale prefix, and `Link` localizes it again for the target locale, so `/de/kasse` links to `/en/checkout`. With `prefixMode: "as-needed"`, a link that switches to the default locale keeps its prefix (`/en/checkout`): the proxy stores `en` in the cookie and redirects to `/checkout`, so the stored `de` cannot send the visitor back.

## 7. SEO

`getSeoMetadata` returns the canonical URL, the `hreflang` alternates (with `x-default`) and the OpenGraph locales for a typed route. Map them to Next's `alternates` in `generateMetadata`:

```tsx
// src/app/[locale]/products/[id]/page.tsx
import type { Metadata } from "next";
import { getSeoMetadata } from "@typedintl/core/seo";
import {
  SITE_ORIGIN,
  getTranslations,
  routes,
  setRequestLocale,
} from "../../../../i18n";

type Props = { params: Promise<{ locale: string; id: string }> };

const toLocale = (raw: string) =>
  routes.locales.find((candidate) => candidate === raw) ?? routes.defaultLocale;

// Dynamic route + `generateStaticParams`: Next merges this with the layout's locale params.
export function generateStaticParams() {
  return ["42", "43"].map((id) => ({ id }));
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { locale: raw, id } = await params;
  const locale = toLocale(raw);
  setRequestLocale(locale);
  const t = await getTranslations("product");
  const seo = getSeoMetadata({
    origin: SITE_ORIGIN,
    locale,
    pathname: "/products/[id]",
    params: { id }, // required by the route key, checked by TypeScript
    routes,
  });
  return {
    title: t("title", { id }),
    alternates: { canonical: seo.canonical, languages: seo.languages },
  };
}

export default async function ProductPage({ params }: Props) {
  const { locale, id } = await params;
  setRequestLocale(toLocale(locale));
  const t = await getTranslations("product");
  return (
    <>
      <h1>{t("title", { id })}</h1>
      <p>{t("description")}</p>
    </>
  );
}
```

Set `NEXT_PUBLIC_SITE_ORIGIN` to your production origin; with a `basePath`, include it (`https://example.com/shop`) and every URL keeps it.

`getSitemapEntries` publishes the same alternates in `/sitemap.xml`. Its entries have the shape of `MetadataRoute.Sitemap`, so `app/sitemap.ts` returns them directly and Next.js writes each translation as an `<xhtml:link rel="alternate" hreflang>`:

```ts
// src/app/sitemap.ts
import type { MetadataRoute } from "next";
import { getSitemapEntries } from "@typedintl/core/seo";
import { SITE_ORIGIN, routes } from "../i18n";

// `/sitemap.xml`: one entry per localized URL, each listing its translations as `hreflang`
// alternates (`<xhtml:link>`). Dynamic routes need their params, as in `generateStaticParams`.
export default function sitemap(): MetadataRoute.Sitemap {
  return getSitemapEntries({
    origin: SITE_ORIGIN,
    routes,
    dynamicParams: { "/products/[id]": [{ id: "42" }, { id: "43" }] },
    changeFrequency: "weekly",
  });
}
```

`lastModified`, `changeFrequency` and `priority` take one value for every entry or a function of `{ routeKey, params, locale }` ([reference](SEO-Reference#getsitemapentriesoptions)).

## 8. Route handlers

```ts
// src/app/api/greet/route.ts
import { detectLocale, runWithLocale } from "@typedintl/core/server";
import { getTranslations, routes } from "../../../i18n";

/**
 * Route handlers have no React request scope, so detect the locale yourself and run the work
 * inside `runWithLocale`.
 */
export function GET(request: Request): Promise<Response> {
  const locale = detectLocale(request, {
    locales: routes.locales,
    defaultLocale: routes.defaultLocale,
  });
  return runWithLocale(locale, async () => {
    const t = await getTranslations("home");
    return Response.json(
      { locale, message: t("title", { name: "Ada" }) },
      { headers: { Vary: "Accept-Language, Cookie" } },
    );
  });
}
```

Route handlers have no React request scope, so detect the locale yourself and run the work in `runWithLocale`.

## Without locale-prefixed routing

The example puts the locale in the URL (`/de/kasse`). To keep one URL per page and remember the locale in a cookie, use `prefixMode: "never"` with the same `createProxy`, and keep the `app/[locale]` folder. The proxy detects the locale of every request (the `locale` cookie, then `Accept-Language`, then the default) and rewrites `/checkout` to the internal `/de/checkout` route, so the layout, `setRequestLocale`, `getMessages` and static rendering work exactly as above, and `Link` renders plain hrefs.

```ts
// src/i18n/index.no-prefix.ts
import NextLink from "next/link";
import { defineI18n, type LocaleOf } from "@typedintl/core";
import { createNextIntl } from "@typedintl/core/providers/next";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import config from "../../typedintl.config";
import * as en from "./locales/en";

export const i18n = defineI18n({
  config,
  messages: en,
  load: { de: () => import("./locales/de") },
  syntax: icuSyntax,
});

export const {
  routes,
  getTranslations,
  getMessages,
  setRequestLocale,
  IntlProvider,
  usePathname: useLocalizedPathname,
} = createNextIntl(i18n, {
  prefixMode: "never",
  navigation: { Link: NextLink },
});

export type Locale = LocaleOf<typeof i18n>;
```

```ts
// src/proxy.no-prefix.ts
import { createProxy } from "@typedintl/core/providers/next/proxy";
import { i18n, routes } from "./i18n/index.no-prefix";

// `/checkout` is rewritten to `[locale]/checkout` for the detected locale, with
// `Vary: Accept-Language, Cookie`. `/de/checkout` stores `de` in the cookie and redirects
// to `/checkout`.
export const proxy = createProxy(i18n, { routes });

export const config = { matcher: ["/((?!api|_next|.*\\..*).*)"] };
```

A locale switcher links to the current page under a `/<locale>` prefix, which the proxy turns into a cookie update and a redirect back to the unprefixed URL:

```tsx
// src/components/locale-links.no-prefix.tsx
"use client";

import { routes, useLocalizedPathname } from "../i18n/index.no-prefix";

export function LocaleLinks() {
  const pathname = useLocalizedPathname();
  return (
    <nav>
      {routes.locales.map((locale) => (
        <a
          key={locale}
          href={`/${locale}${pathname === "/" ? "" : pathname}`}
          hrefLang={locale}
        >
          {locale}
        </a>
      ))}
    </nav>
  );
}
```

Trade-offs: every page response depends on the cookie and `Accept-Language` (it carries `Vary: Accept-Language, Cookie`), so shared caches keep one copy per cookie, and there is one URL per page, so `getSeoMetadata` and `getSitemapEntries` have no `hreflang` alternates to offer and search engines index only one language. Choose this for authenticated apps and dashboards; keep the prefixed layout for public, SEO-driven sites. An app without a `[locale]` segment can instead pass the locale detected in its own proxy through a request header and read it with `resolveLocale` ([reference](Next.js-Reference#createnextintli18n-options--createnextintlconfig)), at the cost of dynamic rendering.

## Precompiled ICU: `withTypedintl`

```ts
// next.config.ts
import { withTypedintl } from "@typedintl/cli/next";
import type { NextConfig } from "next";

const config: NextConfig = {
  // typedintl is a workspace package here; consumers installing from npm do not need this.
  transpilePackages: [],
};

// Precompiles each catalog's ICU messages at build time (webpack and Turbopack) and swaps
// `@typedintl/core/syntax/icu` for its parser-free build, so the ICU parser never reaches the client.
// `root` is where typedintl.config.ts lives, so `next build <dir>` works from any directory.
export default withTypedintl(config, { root: import.meta.dirname });
```

`withTypedintl` from `@typedintl/cli/next` changes nothing in the app code: `src/i18n/index.ts` keeps `icuSyntax` from `@typedintl/core/syntax/icu`. For both bundlers, and for server and client compilations alike, it:

- runs a loader on each catalog module (the `catalogs` globs of `typedintl.config.ts`, `.ts`, `.js` or `.json`) that appends `registerCompiled({...IR})`, the catalog's messages parsed at build time with the app's own `@typedintl/core`. A JSON catalog becomes a JavaScript module with the same default and named exports. An invalid ICU message fails the build at its `file:line:column`.
- fails the build on a catalog key named `__proto__`, `constructor` or `prototype`, and marks the catalogs it could verify with `trustedCatalog` (from `@typedintl/core/trust`), so loading them skips the runtime key scan. This part runs for every `config.syntax` and with `precompile: false` too; see [build-verified catalogs](Organizing-Translations#build-verified-catalogs).
- aliases the exact specifier `@typedintl/core/syntax/icu` to `@typedintl/core/syntax/icu/precompiled`, the same API without the parser. webpack gets `resolve.alias["@typedintl/core/syntax/icu$"]` and `module.rules` entries; Turbopack gets `turbopack.resolveAlias` and `turbopack.rules`. On Next 16 the rules use `condition: { all: [{ not: "foreign" }, ...] }`; Next 15 has no `condition`, so there is one rule per catalog glob instead (keyed `./<glob>`, which never matches `node_modules`).

Dependencies keep the parser, as with Vite: importers in `node_modules` that name `@typedintl/core/syntax/icu` are rewritten to import the real parser (they may format templates no catalog glob lists). This needs webpack or Next 16 on Turbopack; Next 15's Turbopack rules have no `foreign` condition, so there `node_modules` importers get the alias. Modules of your own that format strings that are not in a catalog can keep the parser with `exclude`: `withTypedintl(config, { exclude: ["src/admin/**"] })` rewrites their `@typedintl/core/syntax/icu` imports the same way.

In this example that takes the ICU parser out of the client bundle, about 8 KB gzip. Both `next build` (Turbopack) and `next build --webpack` are checked: `pnpm build` runs each and then `scripts/assert-no-icu-parser.mjs`. The plugin is verified with Next 15.5 and 16.4 on both bundlers. Pass `{ precompile: false }` to keep the parser and only check ICU syntax (and the catalog keys). `root` defaults to `process.cwd()`; it is set to `import.meta.dirname` above so `next build examples/nextjs-app-router` from the repository root finds the config. Turbopack runs the loader with plain-JSON options. A catalog that the loader cannot read statically keeps the parser for that module, with a build warning. Editing `typedintl.config.ts` during `next dev` reloads the loader's setup.

## Checks and CI

```ts
// typedintl.config.ts
import { defineConfig } from "@typedintl/core/config";

// Read by the app (`defineI18n({ config })` in src/i18n/index.ts) and by the CLI (`typedintl check`).
export default defineConfig({
  locales: ["en", "de"], // the first is the default
  syntax: "icu",
  catalogs: "src/i18n/locales/{locale}/{namespace}.ts",
  include: ["src/**/*.{ts,tsx}"],
  dynamicPrefixes: ["common.language."],
});
```

**`package.json`** (scripts)

```json
{
  "build": "next build --webpack && node scripts/assert-no-icu-parser.mjs && next build && node scripts/assert-no-icu-parser.mjs",
  "typecheck": "tsc --noEmit",
  "i18n:check": "typedintl check",
  "check": "pnpm typecheck && pnpm i18n:check"
}
```

`typedintl check` fails the build on a key used in code but missing from the default catalog, a missing translation, a placeholder mismatch between locales and a missing plural category. `dynamicPrefixes` covers the one dynamic key in the example (``t(`language.${locale}`)``). Run it in CI next to `next build`.

## SSR and hydration

- The locale always comes from the URL (`params.locale`), never from the browser, so the server and the client render the same text.
- The client bundles only the default locale's catalog. Client Components need the current locale's messages on the first render, so the layout sends a lazy locale's messages with `getMessages()` and `<IntlProvider messages>` renders with them, on the server and during hydration. Without them, a lazy locale renders its keys' fallbacks on the server, and a development warning says so (see [Organizing translations](Organizing-Translations#lazy-loading-locales-and-namespaces)).
- Do not read `Date.now()` in a Client Component render. Pass `now` to `<IntlProvider>` so `useNow()` is the same on both sides.
- Dates in messages are formatted in the host's time zone unless you set `timeZone` on `defineI18n` (or `createNextIntl`). Set it so the server and the browser agree.

## Testing

- Unit-test messages with `createTestIntl`, which records missing keys in `intl.missing` (see [Getting started](Getting-Started#testing)).
- Test the proxy as a function: build a `NextRequest` with an `Accept-Language` header and assert on the redirect `Location` and the rewrite header.
- For a smoke test, start the app and request each locale: `curl -s -H "Accept-Language: de" localhost:3000/checkout -i` should answer `307` to `/de/kasse`, and `curl -s localhost:3000/de/kasse` should contain German text, including text rendered by Client Components.

## Common pitfalls

- **404 on a localized URL.** The proxy must rewrite `/de/kasse` to `/de/checkout`. If you do not use localized `pathnames`, a prefix-only proxy is enough.
- **Redirect loop.** A request that matches no route must not be redirected to itself. The proxy rewrites, never redirects, a request that is already the public URL for its locale.
- **German text shows English on the server.** A lazy locale's messages are not in the client bundle: pass `messages={await getMessages()}` to the client `IntlProvider`. The client `setRequestLocale` does nothing during SSR.
- **A page that is suddenly dynamic.** Reading `headers()` or `cookies()` opts out of static rendering. Detection belongs in the proxy, and pages use `setRequestLocale`.
- **Unconfigured locale in `params`.** `params.locale` is any string. Narrow it with `routes.locales.find(...)` and call `notFound()`.
- **Calling a client hook on the server.** `useTranslations` and `useLocale` throw in Server Components. Use `getTranslations` there.
- **Typing deeper than 8 levels.** Keys below the eighth level are not typed. Flatten the catalog.
