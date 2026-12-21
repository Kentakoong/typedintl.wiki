A complete, working setup for the App Router on Next.js 16: a `[locale]` segment, localized and typed routes, locale detection with a cookie, static rendering, SEO metadata, and Server and Client Components that read the same namespaces.

The code below is copied from [`examples/nextjs-app-router`](https://github.com/Kentakoong/typedintl/tree/main/examples/nextjs-app-router), which is the source of truth: it is type-checked, passes `typedintl check` and is built in CI with both Turbopack and webpack. Clone the repository and run it with `pnpm --filter @typedintl-examples/nextjs-app-router dev`.

## Prerequisites

- Next.js 14, 15 or 16 with the App Router, React 18 or 19, TypeScript 5.4 or newer.
- `pnpm add @typedintl/core` and `pnpm add -D @typedintl/cli`.
- The build plugin `withTypedintl` ([below](#precompiled-icu-withtypedintl)) needs Next 15.5+ or 16.4+. It is what loads each namespace in the locale being rendered. On Turbopack that takes Next 16; on Next 15, use webpack.

## File layout

```text
src/
  proxy.ts                 createProxy(i18n, { routes }) (Next 16; `middleware.ts` on Next 14 and 15)
  i18n/
    index.ts               the ONE module: defineI18n + createNextIntl (server and client)
    api-errors.ts          the error registry, loaded on first use
    locales/en/<namespace>.ts      export default defineMessages({ ... })
    locales/de/<namespace>.ts      export default { ... } satisfies TranslationOf<typeof ns>
  app/
    [locale]/layout.tsx    <html lang dir>, generateStaticParams, setRequestLocale, getMessages
    [locale]/providers.tsx client wrapper around <IntlProvider messages>
    [locale]/page.tsx, checkout/page.tsx, products/[id]/page.tsx
    sitemap.ts             getSitemapEntries, returned as MetadataRoute.Sitemap
    api/greet/route.ts     route handler with runWithLocale
    api/error-facts/route.ts  route handler that reads the registry without an error client
  components/              Client Components using useTranslations(namespace) and useErrorClient()
package.json               "imports": { "#locales/*": "./src/i18n/locales/en/*.ts" }
typedintl.config.ts        locales, syntax, catalog pattern (read by the app, the CLI and withTypedintl)
next.config.ts             withTypedintl(): namespaces per locale, ICU precompiled, no parser in the client
scripts/assert-no-icu-parser.mjs
```

**Why `.ts` catalogs, one file per namespace.** Each file is a namespace. `defineMessages` infers keys and ICU parameters from the English words, and the module is what code imports to translate. One file per feature (`common`, `home`, `checkout`, `product`) keeps diffs small and lets each page load only the words it renders. `common` holds what every page shares, the other files belong to one feature each.

## 1. Write the catalogs

The default locale is the source of truth: its file is `export default defineMessages({ ... })`. Every other locale's file exports plain words checked with `satisfies TranslationOf<typeof ns>`, so a missing or extra key is a compile error. Nesting is free up to 8 levels (`checkout.payment.card.errors.expired` is 5 deep).

```ts
// src/i18n/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

// Nested keys stay readable up to the type-level depth limit of 8 segments:
// `checkout.payment.card.errors.expired` is 5 deep.
export default defineMessages({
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
        expired: "This card expired {days, plural, one {# day} other {# days}} ago.",
      },
    },
  },
});
```

```ts
// src/i18n/locales/de/checkout.ts
import type { TranslationOf } from "@typedintl/core";
import type checkout from "#locales/checkout";

export default {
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
        expired: "Diese Karte ist vor {days, plural, one {# Tag} other {# Tagen}} abgelaufen.",
      },
    },
  },
} satisfies TranslationOf<typeof checkout>;
```

Code imports a namespace by a name with no language, `#locales/checkout`. One `imports` entry in `package.json` maps those names to the English files:

```json
{
  "imports": {
    "#locales/*": "./src/i18n/locales/en/*.ts"
  }
}
```

There are no per-locale barrels: `withTypedintl` turns `import checkout from "#locales/checkout"` into the namespace, which loads the words of the locale being rendered on demand. An existing app moves to this layout with `typedintl migrate` ([Migrating](Migrating-to-typedintl)).

## 2. Create the instance once

```ts
// src/i18n/index.ts
import { defineI18n, type LocaleOf } from "@typedintl/core";
import { bindErrors } from "@typedintl/core/errors";
import { namespaces } from "@typedintl/core/namespace";
import { createNextIntl } from "@typedintl/core/providers/next";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import NextLink from "next/link";
import errors from "#locales/errors";
import config from "../../typedintl.config";

// Locales and syntax, shared with the CLI through `typedintl.config.ts`. No `messages`: each
// namespace is its catalog module, which `withTypedintl` turns into a namespace that loads the
// words of the locale being rendered, German included, on demand.
//
// The error registry loads on first use: `bindErrors(() => import(...))` keeps it out of the first
// load, and its messages are the `errors` namespace (checked from the registry's type alone).
export const i18n = defineI18n({
  config,
  syntax: icuSyntax,
  load: namespaces(),
  errors: bindErrors(() => import("./api-errors"), { namespace: errors }),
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
  useErrorClient,
  useLocale,
  Link,
  usePathname: useLocalizedPathname,
  getPathname,
} = createNextIntl(i18n, {
  // "always": every URL names its locale (`/en/checkout`, `/de/kasse`). There is no unprefixed
  // default-locale URL for a cookie to fight with, and every page has one canonical URL.
  prefixMode: "always",
  // Typed routes: `routes.withLocale()` accepts only these keys, with their params. `Link`,
  // `getPathname` and `getSeoMetadata` take any path (concrete URLs, `usePathname()`), unchecked.
  pathnames: {
    "/": "/",
    "/checkout": { en: "/checkout", de: "/kasse" },
    "/products/[id]": { en: "/products/[id]", de: "/produkte/[id]" },
  },
  navigation: { Link: NextLink },
});

export type Locale = LocaleOf<typeof i18n>;

export const SITE_ORIGIN = process.env["NEXT_PUBLIC_SITE_ORIGIN"] ?? "http://localhost:3000";
```

`defineI18n` takes the locales and the syntax from `typedintl.config.ts` (the file the CLI reads). `load: namespaces()` from `@typedintl/core/namespace` means the words come from the namespaces the code imports, not from one catalog: there is no `messages` option. `createNextIntl(i18n, options)` reuses the instance's locales, loading, syntax and `timeZone` and adds the routing: `prefixMode`, `pathnames` (or a prebuilt `routes`), `navigation` and, on the server, `getRootParamLocale` / `resolveLocale`.

**Namespaces.** A component passes the namespace it imports: `await getTranslations(checkout)` in a Server Component, `useTranslations(checkout)` in a Client Component, and `getTranslations(checkout, "summary")` for a subtree. The `t` they return is typed by that namespace's words. Each locale's words are a chunk of their own, loaded when a render needs them; the server loads them once per process. Without the build plugin a namespace carries only the default locale's words. See [Organizing translations](Organizing-Translations#lazy-loading-locales-and-namespaces).

**Dates.** Set `timeZone` (an IANA zone such as `"Europe/Berlin"`) on `defineI18n` or in the `createNextIntl` options when messages format dates (`{d, date}`): the server and the browser then render the same text, and hydration matches.

Both Server and Client Components import this module. The package resolves `@typedintl/core/providers/next` to a server build in the `react-server` graph and to a client build everywhere else, and both return the same shape.

`prefixMode: "always"` gives every page exactly one URL per locale (`/en/checkout`, `/de/kasse`). With `"as-needed"` the unprefixed URL belongs to the default locale, and the proxy sends a visitor whose cookie or `Accept-Language` names another locale from `/` to `/de`; a link that switches back to the default locale goes through `/en/...` so the proxy can update the cookie first. Pick `"as-needed"` if you want the default locale to own `/`.

`pathnames` is the typed route table: `routes.withLocale` only accepts its keys and requires the params of dynamic segments. `Link`, `getPathname` and `getSeoMetadata` take any path, a route key or a concrete URL such as the result of `usePathname()`, and do not check it against the table, so keep the paths you pass them in step with `pathnames`.

## 3. Detect the locale in the proxy

```ts
// src/proxy.ts
import { createProxy } from "@typedintl/core/providers/next/proxy";
import { i18n, routes } from "./i18n";

// Next.js 16 calls this file `proxy.ts` (on Next 14 and 15 it is `middleware.ts`, exporting
// `middleware`). It rewrites `/de/kasse` to the `[locale]/checkout` route, and remembers the locale
// a URL names in the `locale` cookie. `/` and `/checkout` name no locale: it detects one (cookie,
// then Accept-Language), redirects to the localized URL and adds `Vary`.
export const proxy = createProxy(i18n, { routes });

export const config = {
  // Everything except API routes, Next internals and files with an extension.
  matcher: ["/((?!api|_next|.*\\..*).*)"],
};
```

`createProxy` from `@typedintl/core/providers/next/proxy` builds the whole proxy from the route table, in every prefix mode. Its options:

- `routes` (required): the route table.
- `cookie`: a name, or [`SetLocaleCookieOptions`](Server-Reference#setlocalecookieoptions) such as `{ name: "locale", domain: ".example.com", maxAge }`; `false` neither reads nor writes it. The cookie is validated when `createProxy` is called: an invalid name, path or domain, a `sameSite` other than `"Lax"`, `"Strict"` or `"None"`, or `sameSite: "None"` without `secure: true` throws a `TypeError` at startup.
- `localeDetection`: `false` serves URLs without a locale in the default locale.
- `preferred`: a function of the request, which may be async, returning the user's own choice (an account's language). It wins over the URL and detection: a page in another locale is redirected to the chosen one's URL, and the cookie is set to it. Returning `null` or `undefined` falls through; one that throws or rejects is logged and ignored. With it, the proxy returns a promise.
- `ignoredPaths`: prefixes (or a function of the pathname) the proxy passes through untouched, for paths the `matcher` cannot express. `preferred` is not called for them.

Its behavior:

- A URL that names its locale (`/de/kasse`) is rewritten to the internal route. `/de/kasse` becomes `/de/checkout`, because there is no `app/[locale]/kasse` folder. Passing such a URL through unchanged would 404. If the `locale` cookie holds another locale, the response sets it to `de`, so a visitor who follows a German link keeps German.
- The internal slug under a locale (`/de/checkout`) is redirected with a 308 to its public URL (`/de/kasse`), so a page has one canonical URL. `/de/kasse` is already public, so it is rewritten and there is no loop.
- Any other URL names no locale, so the locale is detected: the `locale` cookie, then `Accept-Language`, then `defaultLocale`. The visitor is redirected with a 307 to the URL for that locale: `/checkout` with `Accept-Language: de` becomes `/de/kasse`, and a visitor with a `locale=de` cookie who opens `/` lands on `/de`.
- Only responses that depended on detection get `Vary: Accept-Language, Cookie`, so shared caches never serve one visitor's language to another, while pages whose URL names the locale stay cacheable. Redirects that depend on detection also carry `Cache-Control: no-store`.
- A path is read as the URL it is: escapes of unreserved characters are decoded before the locale segment is matched (`/%64e/kasse` is `/de/kasse`), and an encoded `%2F` never becomes a separator.

The `basePath` of `next.config.ts` is kept on every URL the proxy builds. One domain per locale is not supported. The [reference](Next.js-Reference#createproxyi18n-options) has the status codes for each prefix mode.

## 4. Layout and provider

```tsx
// src/app/[locale]/layout.tsx
import { getLocaleInfo } from "@typedintl/core/seo";
import { notFound } from "next/navigation";
import type { ReactNode } from "react";
import common from "#locales/common";
import { LocaleSwitcher } from "../../components/locale-switcher";
import { Link, getMessages, getTranslations, routes, setRequestLocale } from "../../i18n";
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
  const t = await getTranslations(common);
  const { lang, dir } = getLocaleInfo(locale);

  return (
    <html lang={lang} dir={dir}>
      <body>
        {/* The locale of the URL: Client Components load the namespaces they import in it. */}
        <Providers messages={await getMessages()}>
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

import type { ClientMessages } from "@typedintl/core/providers/next";
import type { ReactNode } from "react";
import { IntlProvider, type Locale } from "../../i18n";

/**
 * The server build of `IntlProvider` throws (a Server Component cannot provide client context),
 * so Client Components get their provider from this thin client wrapper. `messages` (from
 * `getMessages()` in the layout) carry the locale of the URL: server and client render the same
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

`setRequestLocale(locale)` pins the locale for the request, so Server Components can call `getTranslations()` without a `params` prop and the pages stay statically rendered. It throws a `RangeError` for a locale the config does not list, so check `params.locale` first (call `notFound()` for others), as the layout above does. Call it in the layout and in every page (layouts and pages render independently). The server build of `IntlProvider` throws when rendered directly. Keep the provider in the client wrapper shown above.

`getMessages()` returns plain data for the client `IntlProvider` (`{ locale, catalog, icu? }`), which takes its `locale` from it, so Client Components render in the locale of the URL on the server and in the browser. The words of Client Components travel with the page: `withTypedintl` wraps each route segment whose Client Components import namespaces, and the segment sends their words, in the request's locale, with its RSC payload. The browser has them before hydration and on a client navigation, without a request of its own. Do not call the client `setRequestLocale` to choose the server render's locale: during SSR it is a no-op, because the client instance is shared between requests.

## 5. Server Components and rich text

```tsx
// src/app/[locale]/page.tsx
import { getSeoMetadata } from "@typedintl/core/seo";
import type { Metadata } from "next";
import home from "#locales/home";
import { Inbox } from "../../components/inbox";
import { SITE_ORIGIN, getLocale, getTranslations, routes, setRequestLocale } from "../../i18n";

type Props = { params: Promise<{ locale: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { locale: raw } = await params;
  const locale = routes.locales.find((candidate) => candidate === raw) ?? routes.defaultLocale;
  setRequestLocale(locale);
  const t = await getTranslations(home);
  const seo = getSeoMetadata({ origin: SITE_ORIGIN, locale, pathname: "/", routes });
  return {
    title: t("title", { name: "Ada" }),
    description: t("subtitle"),
    // canonical + hreflang (`alternates.languages`, including `x-default`).
    alternates: { canonical: seo.canonical, languages: seo.languages },
    openGraph: { locale: seo.openGraph.locale, alternateLocale: seo.openGraph.alternateLocale },
  };
}

export default async function HomePage({ params }: Props) {
  const { locale: raw } = await params;
  setRequestLocale(routes.locales.find((candidate) => candidate === raw) ?? routes.defaultLocale);
  const t = await getTranslations(home);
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

`getTranslations(home)` returns a `t` typed by the `home` namespace's words: a wrong key, a missing parameter or an unknown parameter is a type error. ICU plurals and rich-text tags work as on the client: each tag needs a renderer, and the result is a `ReactNode`. A second argument scopes `t` to a subtree, as the checkout page does:

```tsx
// src/app/[locale]/checkout/page.tsx
import checkout from "#locales/checkout";
import { CheckoutForm } from "../../../components/checkout-form";
import { getTranslations, routes, setRequestLocale } from "../../../i18n";

type Props = { params: Promise<{ locale: string }> };

const toLocale = (raw: string) =>
  routes.locales.find((candidate) => candidate === raw) ?? routes.defaultLocale;

export default async function CheckoutPage({ params }: Props) {
  setRequestLocale(toLocale((await params).locale));
  const t = await getTranslations(checkout);
  // A subtree of the namespace: keys below `summary`.
  const tSummary = await getTranslations(checkout, "summary");
  return (
    <>
      <h1>{t("title")}</h1>
      <p>{tSummary("items", { count: 3 })}</p>
      <p>{tSummary("total", { amount: 59.9 })}</p>
      <CheckoutForm />
    </>
  );
}
```

## 6. Client Components

```tsx
// src/components/inbox.tsx
"use client";

import { useState } from "react";
import home from "#locales/home";
import { useTranslations } from "../i18n";

/** A Client Component: `useTranslations(home)` is typed by the `home` namespace's words. */
export function Inbox() {
  const t = useTranslations(home);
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
// src/components/checkout-form.tsx
"use client";

import { useState } from "react";
import checkout from "#locales/checkout";
import { useTranslations } from "../i18n";

export function CheckoutForm() {
  const t = useTranslations(checkout);
  const [card, setCard] = useState("");
  const [expiredDays, setExpiredDays] = useState<number | null>(null);
  const missing = card.trim().length === 0;

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        // Pretend the payment API said the card expired 3 days ago.
        setExpiredDays(missing ? null : 3);
      }}
    >
      <h2>{t("payment.title")}</h2>
      <label>
        {t("payment.card.label")}
        <input value={card} onChange={(event) => setCard(event.target.value)} />
      </label>
      {/* Deep key: checkout.payment.card.errors.* */}
      <p role="alert">
        {expiredDays === null ? "" : t("payment.card.errors.expired", { days: expiredDays })}
      </p>
      <button type="submit">{t("payment.card.submit")}</button>
      {missing ? <p>{t("payment.card.errors.required")}</p> : null}
    </form>
  );
}
```

```tsx
// src/components/locale-switcher.tsx
"use client";

import common from "#locales/common";
import { Link, routes, useLocale, useLocalizedPathname, useTranslations } from "../i18n";

/**
 * `usePathname()` returns the pathname without the locale prefix, and `Link` localizes it again
 * for the target locale (so `/de/kasse` becomes `/en/checkout`).
 */
export function LocaleSwitcher() {
  const t = useTranslations(common);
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

`useTranslations(namespace)` is the client counterpart of `getTranslations(namespace)`, with the same types; it throws in a Server Component. `useLocalizedPathname()` returns the pathname without the locale prefix, and `Link` localizes it again for the target locale, so `/de/kasse` links to `/en/checkout`. With `prefixMode: "as-needed"`, a link that switches to the default locale keeps its prefix (`/en/checkout`): the proxy stores `en` in the cookie and redirects to `/checkout`, so the stored `de` cannot send the visitor back.

## 7. SEO

`getSeoMetadata` returns the canonical URL, the `hreflang` alternates (with `x-default`) and the OpenGraph locales for a route. `seo.openGraph.locale` is in Open Graph's `language_TERRITORY` form (`en` is `en_US`, `de` is `de_DE`). Map them to Next's `alternates` in `generateMetadata`:

```tsx
// src/app/[locale]/products/[id]/page.tsx
import { getSeoMetadata } from "@typedintl/core/seo";
import type { Metadata } from "next";
import product from "#locales/product";
import { SITE_ORIGIN, getTranslations, routes, setRequestLocale } from "../../../../i18n";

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
  const t = await getTranslations(product);
  const seo = getSeoMetadata({
    origin: SITE_ORIGIN,
    locale,
    pathname: "/products/[id]",
    params: { id }, // fills the dynamic segment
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
  const t = await getTranslations(product);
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
import { getSitemapEntries } from "@typedintl/core/seo";
import type { MetadataRoute } from "next";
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
import home from "#locales/home";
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
    const t = await getTranslations(home);
    return Response.json(
      { locale, message: t("title", { name: "Ada" }) },
      { headers: { Vary: "Accept-Language, Cookie" } },
    );
  });
}
```

Route handlers have no React request scope, so detect the locale yourself and run the work in `runWithLocale`. `getTranslations(home)` loads the namespace's words in that locale, as in a Server Component.

## 9. Errors that load on demand

A typed [error contract](Error-Contract) fits the same layout. The registry module imports only the light `@typedintl/core/errors/registry` entry, so code that reads the registry's facts (a route handler, say) never loads the error client:

```ts
// src/i18n/api-errors.ts
import { defineErrors, p } from "@typedintl/core/errors/registry";

/**
 * A registry module for code that reads error facts synchronously (status, retryable, params,
 * the legacy number of a code): it imports only the light subpath, so the error client stays out
 * of what loads this file.
 */
export const apiErrors = defineErrors({
  name: "shop-api",
  version: "1.0.0",
  domains: ["cart"],
  codes: {
    "cart.limit": { status: 409, surface: "field", params: { max: p.integer() } },
    "cart.busy": { status: 503, retryable: true },
  },
  extensions: {
    "x-code-list": { schemaVersion: 3, legacyNumericCodes: { "cart.limit": [3101] } },
  },
} as const);
```

Its messages are the `errors` namespace, checked from the registry's type alone, so the catalog never imports the registry's value and puts it back in the first load:

```ts
// src/i18n/locales/en/errors.ts
import { defineMessages } from "@typedintl/core";
import { errorMessages } from "@typedintl/core/errors";
import type { apiErrors } from "../../api-errors";

// Checked from the registry's type alone: `import type` keeps the registry module out of the
// first load, and a missing code, an undeclared {param} or a stale key is still a compile error.
export default defineMessages(
  errorMessages<typeof apiErrors, "icu">()({
    cart: {
      limit: { message: "You can add at most {max, number} items.", title: "Cart is full" },
      busy: { message: "The cart is busy. Try again in a moment." },
    },
    generic: {
      client: { message: "That did not work. Check your input and try again." },
      server: { message: "Something went wrong on our side." },
      network: { message: "You seem to be offline." },
    },
    support: "Error ID: {id}",
  }),
);
```

`bindErrors(() => import("./api-errors"), { namespace: errors })` in `src/i18n/index.ts` binds the loader; `useErrorClient` comes out of `createNextIntl` beside `useTranslations`. In a Client Component it loads the error namespace's messages itself, so a component that only calls it needs no `useTranslations(errors)` beside it. It never suspends by default: the server and the hydrating browser render the generic copy (they always match), and the real message follows right after hydration. `useErrorClient({ suspense: true })` waits for the registry under `Suspense` (React 19), so the server-rendered HTML holds the real message:

```tsx
// src/components/cart-problem.tsx
"use client";

import { Suspense } from "react";
import { useErrorClient } from "../i18n";

/** The error client of a registry that loads on first use, read with `suspense: true`. */
function Message({ max }: { max: number }) {
  // Waits for the registry module under the nearest Suspense boundary (React 19).
  const client = useErrorClient({ suspense: true });
  const shown = client.present(client.from({ code: "cart.limit", status: 409, params: { max } }));
  return (
    <section data-testid="cart-problem">
      <h2>{shown.title}</h2>
      <p>{shown.message}</p>
    </section>
  );
}

export function CartProblem({ max }: { max: number }) {
  return (
    <Suspense fallback={<p data-testid="cart-problem">...</p>}>
      <Message max={max} />
    </Suspense>
  );
}

/**
 * The same without `suspense`: the server and the hydrating browser render the generic copy
 * (they always match), and the real message follows right after hydration.
 */
export function CartProblemLive({ max }: { max: number }) {
  const client = useErrorClient();
  const shown = client.present(client.from({ code: "cart.limit", status: 409, params: { max } }));
  return (
    <section data-testid="cart-problem-live">
      <h2>{shown.title}</h2>
      <p>{shown.message}</p>
    </section>
  );
}
```

In Server Components, route handlers and Server Actions, `await getErrorClient()` waits for the registry to load. A route handler that needs only facts reads them synchronously, with no client:

```ts
// src/app/api/error-facts/route.ts
import { codeFromLegacyNumber, errorFacts, isKnownCode } from "@typedintl/core/errors/registry";
import { apiErrors } from "../../../i18n/api-errors";

/** What a route handler reads from the registry without an error client. */
export function GET(request: Request): Response {
  const code = new URL(request.url).searchParams.get("code") ?? "";
  return Response.json({
    known: isKnownCode(apiErrors, code),
    facts: errorFacts(apiErrors, code) ?? null,
    legacy: codeFromLegacyNumber(apiErrors, 3101) ?? null,
  });
}
```

## Without locale-prefixed routing

The example puts the locale in the URL (`/de/kasse`). To keep one URL per page and remember the locale in a cookie, use `prefixMode: "never"` with the same `createProxy`, and keep the `app/[locale]` folder. The proxy detects the locale of every request (the `locale` cookie, then `Accept-Language`, then the default) and rewrites `/checkout` to the internal `/de/checkout` route, so the layout, `setRequestLocale`, `getMessages` and static rendering work exactly as above, and `Link` renders plain hrefs.

```ts
// src/i18n/index.no-prefix.ts
import { defineI18n, type LocaleOf } from "@typedintl/core";
import { namespaces } from "@typedintl/core/namespace";
import { createNextIntl } from "@typedintl/core/providers/next";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import NextLink from "next/link";
import config from "../../typedintl.config";

export const i18n = defineI18n({ config, syntax: icuSyntax, load: namespaces() });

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
        <a key={locale} href={`/${locale}${pathname === "/" ? "" : pathname}`} hrefLang={locale}>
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

const config: NextConfig = { reactStrictMode: true };

// Loads each namespace per locale and precompiles each catalog's ICU messages at build time
// (webpack and Turbopack), and swaps `@typedintl/core/syntax/icu` for its parser-free build, so the
// ICU parser never reaches the client. `root` is where typedintl.config.ts lives, so
// `next build <dir>` works from any directory.
export default withTypedintl(config, { root: import.meta.dirname });
```

`withTypedintl` from `@typedintl/cli/next` changes nothing in the app code: `src/i18n/index.ts` keeps `icuSyntax` from `@typedintl/core/syntax/icu`. For both bundlers, and for server and client compilations alike, it:

- turns each import of a default-locale catalog module that exports `defineMessages(...)` (`#locales/checkout`) into the namespace, which imports each locale's words as a chunk of its own when a render needs them. Nothing is written to disk. A route segment whose Client Components import namespaces sends their words with its RSC payload. This needs webpack, or Turbopack on Next 16; Turbopack on Next 15 renders every locale in the default locale's words, and the plugin warns.
- runs a loader on each catalog module (the `catalogs` globs of `typedintl.config.ts`, `.ts` or `.js` modules) that appends `registerCompiled({...IR})`, the catalog's messages parsed at build time with the app's own `@typedintl/core`. An invalid ICU message fails the build at its `file:line:column`.
- fails the build on a catalog key named `__proto__`, `constructor` or `prototype`, and marks the catalogs it could verify with `trustedCatalog` (from `@typedintl/core/trust`), so loading them skips the runtime key scan. This part runs for every `config.syntax` and with `precompile: false` too; see [build-verified catalogs](Organizing-Translations#build-verified-catalogs).
- aliases the exact specifier `@typedintl/core/syntax/icu` to `@typedintl/core/syntax/icu/precompiled`, the same API without the parser. webpack gets `resolve.alias["@typedintl/core/syntax/icu$"]` and `module.rules` entries; Turbopack gets `turbopack.resolveAlias` and `turbopack.rules`. On Next 16 the rules use `condition: { all: [{ not: "foreign" }, ...] }`; Next 15 has no `condition`, so there is one rule per catalog glob instead (keyed `./<glob>`, which never matches `node_modules`).

Dependencies keep the parser, as with Vite: importers in `node_modules` that name `@typedintl/core/syntax/icu` are rewritten to import the real parser (they may format templates no catalog glob lists). This needs webpack or Next 16 on Turbopack; Next 15's Turbopack rules have no `foreign` condition, so there `node_modules` importers get the alias. Modules of your own that format strings that are not in a catalog can keep the parser with `exclude`: `withTypedintl(config, { exclude: ["src/admin/**"] })` rewrites their `@typedintl/core/syntax/icu` imports the same way.

In this example that takes the ICU parser out of the client bundle, about 8 KB gzip. Both `next build` (Turbopack) and `next build --webpack` are checked: `pnpm build` runs each and then `scripts/assert-no-icu-parser.mjs`. The example uses Next 16.5. A separate Next 15.5 consumer build also passes with webpack. Pass `{ precompile: false }` to keep the parser and only check ICU syntax (and the catalog keys), or `{ precompile: "client" }` to precompile the browser build only, for size-capped servers. `root` defaults to `process.cwd()`; it is set to `import.meta.dirname` above so `next build examples/nextjs-app-router` from the repository root finds the config. Turbopack runs the loader with plain-JSON options. A catalog that the loader cannot read statically keeps the parser for that module, with a build warning. Editing `typedintl.config.ts` during `next dev` reloads the loader's setup, and an edited language file updates in place.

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
  // The shop's name reads the same in every locale: `untranslated` skips it.
  rules: { untranslated: ["warning", { allow: ["Typed Shop"] }] },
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

`typedintl check` fails the build on a key used in code but missing from the default catalog, a missing translation, a placeholder mismatch between locales and a missing plural category. The one dynamic key in the example, ``t(`language.${locale}`)``, needs no configuration: `check` reads the keys it can name from the type of `locale` (`"en" | "de"`). Run it in CI next to `next build`.

## SSR and hydration

- The locale always comes from the URL (`params.locale`), never from the browser, so the server and the client render the same text.
- Each locale's words of a namespace are a chunk of their own. A page sends the words its Client Components use, in its locale, with its RSC payload, so they render with them on the server and during hydration, and a German page loads German words only.
- Do not read `Date.now()` in a Client Component render. Pass `now` to `<IntlProvider>` so `useNow()` is the same on both sides.
- Dates in messages are formatted in the host's time zone unless you set `timeZone` on `defineI18n` (or `createNextIntl`). Set it so the server and the browser agree.

## Testing

- Unit-test messages with `createTestIntl`, which records missing keys in `intl.missing` (see [Getting started](Getting-Started#testing)).
- Test the proxy as a function: build a `NextRequest` with an `Accept-Language` header and assert on the redirect `Location` and the rewrite header.
- For a smoke test, start the app and request each locale: `curl -s -H "Accept-Language: de" localhost:3000/checkout -i` should answer `307` to `/de/kasse`, and `curl -s localhost:3000/de/kasse` should contain German text, including text rendered by Client Components.

## Common pitfalls

- **404 on a localized URL.** The proxy must rewrite `/de/kasse` to `/de/checkout`. If you do not use localized `pathnames`, a prefix-only proxy is enough.
- **Redirect loop.** A request that matches no route must not be redirected to itself. The proxy rewrites, never redirects, a request that is already the public URL for its locale.
- **German pages show English words.** A namespace carries only the default locale's words without the build plugin, and on Turbopack with Next 15. Wrap `next.config.ts` in `withTypedintl`, and use Next 16 or webpack.
- **`TypeError` when the proxy starts.** The cookie options are checked when `createProxy` is called: `sameSite: "None"` needs `secure: true`, and a name, path or domain must be valid in a cookie.
- **A page that is suddenly dynamic.** Reading `headers()` or `cookies()` opts out of static rendering. Detection belongs in the proxy, and pages use `setRequestLocale`.
- **Unconfigured locale in `params`.** `params.locale` is any string. Narrow it with `routes.locales.find(...)` and call `notFound()`.
- **Calling a client hook on the server.** `useTranslations` and `useLocale` throw in Server Components. Use `getTranslations` there.
- **Reading words off the import.** `import checkout from "#locales/checkout"` is a namespace handle, not the words: `checkout.title` is a type error. Pass it to `getTranslations` or `useTranslations`.
- **Typing deeper than 8 levels.** Keys below the eighth level are not typed. Flatten the catalog.
