This guide covers how to pick the locale of a request, tell caches about it, build localized URLs and publish `hreflang` metadata and sitemaps. Framework wiring is in the integration guides: [Next.js App Router](Integrating-with-Next.js), [TanStack Start](Integrating-with-TanStack-Start), [React with Vite](Integrating-with-React-and-Vite) and [Node servers](Integrating-with-Node-Servers).

Two framework-independent subpaths cover everything between an incoming request and a localized page:

- `@typedintl/core/server` detects the locale of a Web-standard `Request`, builds `Vary` and cookie headers, and carries the locale through async code.
- `@typedintl/core/seo` builds localized route tables, `hreflang` metadata and sitemap entries.

Neither depends on React or Next.js. They work in Node 22.12+, Bun, Deno, Cloudflare Workers and any other runtime with `Request`, `Response` and `Headers`. (`runWithLocale` uses `node:async_hooks`, which those runtimes provide or polyfill.)

## Detect the locale

`detectLocale(request, config)` always returns one of `config.locales`, typed as their union. `detectLocaleDetails` also tells you which source won. `defaultLocale` must be one of `locales`: `{ locales: ["en", "th"], defaultLocale: "fr" }` is a type error.

```ts
import { detectLocale, detectLocaleDetails } from "@typedintl/core/server";

const config = {
  locales: ["en", "fr", "zh-Hant"],
  defaultLocale: "en",
} as const;

export function pick(request: Request) {
  const locale = detectLocale(request, config); // "en" | "fr" | "zh-Hant"
  const { source } = detectLocaleDetails(request, config);
  // source: "preferred" | "path" | "cookie" | "accept-language" | "default"
  return { locale, source };
}
```

Priority, first match wins:

1. **`preferred`**: an explicit choice you pass in (for example from a user's account settings). Pass `null` or omit it to skip.
2. **`path`**: the first path segment, when it is exactly one of `locales` (case-insensitively): `/fr/about` gives `fr`, `/fr-route` and `/french` give nothing. Disable with `ignorePath`.
3. **`cookie`**: the cookie named `cookieName` (default `"locale"`). Disable with `ignoreCookie`.
4. **`accept-language`**: the `Accept-Language` header. Disable with `ignoreAcceptLanguage`.
5. **`default`**: `defaultLocale`.

Other options: `pathname` replaces the pathname parsed from `request.url`.

### How matching works

Matching is done by an in-house RFC 4647 style matcher, not by a general-purpose negotiation library:

- Tags are canonicalized (`EN-us` becomes `en-US`). Invalid tags, `*` and `_` separators are ignored.
- Lookup tries the exact tag, then progressively shorter tags (`fr-CA` then `fr`).
- It **never crosses scripts**. A request for `zh-TW` (Traditional) does not match a supported `zh` or `zh-Hans` (Simplified), and `sr-Latn` does not match `sr-Cyrl`. The script is inferred with `Intl.Locale#maximize`, so `zh-TW` is Hant and `zh-CN` is Hans.
- Within the same language and script, the closest supported locale wins, preferring the same region, then your default locale, then declaration order.
- `Accept-Language` is parsed with `q` values (`q=0` is dropped), capped at 4096 characters and 32 entries, and results are cached per header string.

Helpers for your own code: `parseAcceptLanguage(header)`, `canonicalizeLocale(tag)` and `isValidLocale(value, supported?)`.

`isValidLocale(value)` checks that `value` is a well-formed BCP 47 tag. With a `supported` list it also checks that `value` is exactly one of them (`"FR"` is not `"fr"`), and narrows `value` to that union, so it is safe to pass on to `setLocale`. A `string` that fails the check stays a `string`. Use `detectLocale` when you want case-insensitive negotiation instead.

```ts
import { isValidLocale } from "@typedintl/core/server";

const locales = ["en", "th"] as const;

export function fromCookie(value: string | undefined): "en" | "th" {
  return isValidLocale(value, locales) ? value : "en";
}
```

## Headers and cookies

A response that varies by locale must say so, or a CDN may serve one visitor another visitor's language.

```ts
import { applyVaryHeader, createVaryHeader } from "@typedintl/core/server";

createVaryHeader(); // "Accept-Language, Cookie"
createVaryHeader({ existing: "Origin", extra: ["X-Region"] }); // "Origin, Accept-Language, Cookie, X-Region"
createVaryHeader({ existing: "*" }); // "*"

export function withVary(response: Response): Response {
  // merges with an existing Vary header, deduplicated case-insensitively
  applyVaryHeader(response.headers);
  return response;
}
```

Set `acceptLanguage: false` or `cookie: false` if your detection does not use that signal.

## Middleware wrapper

`createLocaleMiddleware` detects the locale, runs your handler inside `runWithLocale`, and adds `Vary` (when the locale was negotiated), an optional locale response header and an optional `Set-Cookie`:

```ts
import { createLocaleMiddleware, getRequestLocale } from "@typedintl/core/server";

const withLocale = createLocaleMiddleware({
  locales: ["en", "fr"],
  defaultLocale: "en",
  setCookie: { maxAge: 31_536_000, sameSite: "Lax", secure: true },
  headerName: "Content-Language",
});

export function handler(request: Request): Promise<Response> {
  return withLocale(request, (req, locale) => {
    getRequestLocale(); // same as `locale`, from anywhere in the async call tree
    return new Response(`locale: ${locale}`);
  });
}
```

| Option       | Default | Meaning                                                                                                                                                                                                                                                                                                         |
| ------------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vary`       | `true`  | Add `Vary` when the locale came from the cookie, `Accept-Language` or the default, listing only the headers detection reads (`ignoreCookie` drops `Cookie`, `ignoreAcceptLanguage` drops `Accept-Language`). A locale named by the path adds none. Pass `VaryHeaderOptions` to customize or `false` to disable. |
| `setCookie`  | `false` | Persist the detected locale. Options: `name`, `path` (`/`), `domain` (host-only), `maxAge` (session cookie), `sameSite` (`Lax`), `httpOnly` (`false`), `secure` (`false`).                                                                                                                                      |
| `headerName` | none    | Response header that receives the locale.                                                                                                                                                                                                                                                                       |

It also accepts every detection option. A cookie name, path, domain or `maxAge` that is not valid in a cookie throws a `TypeError`.

For Next.js middleware, see the [Next.js guide](Integrating-with-Next.js). For Hono, Express and plain Node, see [Node servers](Integrating-with-Node-Servers).

## Request-scoped locale

`runWithLocale(locale, fn)` stores the locale in an `AsyncLocalStorage` for the duration of `fn` (including awaited work) and passes it to `fn`, typed as you passed it. `getRequestLocale()` reads it, returning `undefined` outside a scope. Pass your locales, `getRequestLocale(locales)`, to get the value typed as their union (a stored locale that is not exactly one of them reads as `undefined`). Concurrent requests never see each other's locale.

```ts
import { createIntl } from "@typedintl/core";
import { getRequestLocale, runWithLocale } from "@typedintl/core/server";

const en = { hi: "Hello" } as const;
const fr = { hi: "Bonjour" } as const;

export async function render(locale: "en" | "fr"): Promise<string> {
  return runWithLocale(locale, async () => {
    const intl = createIntl({ defaultLocale: "en", locales: { en, fr } });
    await intl.setLocale(getRequestLocale(["en", "fr"]) ?? "en");
    return intl.t("hi");
  });
}
```

Create an instance per request (they are cheap), or use `getTranslations` from the [Next.js integration](Integrating-with-Next.js), which does this for you.

## `lang` and `dir`

```ts
import { getLocaleInfo } from "@typedintl/core/seo";

getLocaleInfo("ar-EG"); // { lang: "ar-EG", dir: "rtl" }
getLocaleInfo("en"); // { lang: "en", dir: "ltr" }
```

Use it for `<html lang dir>`. It prefers `Intl.Locale#getTextInfo()` and falls back to a table of right-to-left scripts and languages. Invalid tags do not throw.

## Localized routes

`defineLocalizedRoutes` builds a route table that maps canonical routes to per-locale URLs and back.

```ts
import { defineLocalizedRoutes } from "@typedintl/core/seo";

export const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
  pathnames: {
    "/": "/",
    "/about": { en: "/about", de: "/ueber-uns" },
    "/users/[id]": { en: "/users/[id]", de: "/nutzer/[id]" },
    "/docs/[...slug]": "/docs/[...slug]",
  },
});

routes.withLocale("/about", "de"); // "/de/ueber-uns"
routes.withLocale("/about", "en"); // "/about" (as-needed: no prefix for the default locale)
routes.withLocale("/users/[id]", "de", { id: "a b" }); // "/de/nutzer/a%20b" (params are URI-encoded)
routes.withLocale("/docs/[...slug]", "en", { slug: "guides/setup" }); // "/docs/guides/setup"
routes.withLocale.unsafe("/de/ueber-uns", "en"); // "/about" (a prefix for another locale is replaced)
routes.withLocale.unsafe("/about?x=1#top", "de"); // "/de/ueber-uns?x=1#top"
routes.withLocale.unsafe('/about?q="><img>', "de"); // "/de/ueber-uns?q=%22%3E%3Cimg%3E" (the suffix is encoded too)
routes.withoutLocale("/de/ueber-uns"); // "/about"
routes.match("/de/nutzer/42"); // { locale: "de", pathname: "/users/42", routeKey: "/users/[id]", params: { id: "42" }, localeSource: "prefix" }
routes.getAvailableLocales("/about"); // ["en", "de"]
```

`match()` accepts every pathname (an unknown one is its own canonical pathname) and reports in `localeSource` what in the URL named the locale: `"prefix"` (`/de/...`), `"pathname"` (a pathname only that locale uses, such as `/nutzer/42`), or `"none"`, where `locale` is only the default (or the first locale whose pathname matched) and the real locale has to be detected. The Next.js proxy works this way.

| `prefixMode`  | URL for the default locale | URL for other locales | `match()` of an unprefixed, shared path                                                            |
| ------------- | -------------------------- | --------------------- | -------------------------------------------------------------------------------------------------- |
| `"as-needed"` | `/about`                   | `/de/about`           | the default locale, `localeSource: "none"`                                                         |
| `"always"`    | `/en/about`                | `/de/about`           | the default locale, `localeSource: "none"` (not a page URL; redirect it to a prefixed one)         |
| `"never"`     | `/about`                   | `/about`              | the default locale, `localeSource: "none"` (the locale comes from the cookie or `Accept-Language`) |

`trailingSlash: true` ends every localized URL other than `/` with a slash (`/de/ueber-uns/`); set it when the framework does (Next.js `trailingSlash`), so links, the proxy and SEO URLs match the framework's own redirect. `match()` accepts both forms either way. Route tables hold paths without a base path: Next.js adds `basePath` to links, the proxy keeps it, and the SEO helpers take it from the path of `origin`.

### Typed routes

When you pass `pathnames`, `withLocale` and `build` only accept its keys, and the params argument is inferred from the key's dynamic segments:

| Segment       | Param                                 |
| ------------- | ------------------------------------- |
| `[id]`, `:id` | `id: string`, required                |
| `[...slug]`   | `slug: string`, required, `/`-joined  |
| `[[...slug]]` | `slug?: string`, optional, `/`-joined |
| (none)        | no params argument                    |

```ts
import { defineLocalizedRoutes } from "@typedintl/core/seo";

const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
  pathnames: {
    "/about": { de: "/ueber-uns" },
    "/users/[id]": { de: "/nutzer/[id]" },
  },
});

routes.withLocale("/users/[id]", "de", { id: "42" }); // "/de/nutzer/42"
// @ts-expect-error -- "/contact" is not a route
routes.withLocale("/contact", "de");
// @ts-expect-error -- `id` is missing
routes.withLocale("/users/[id]", "de", {});
// @ts-expect-error -- `page` is not a param of this route
routes.withLocale("/users/[id]", "de", { id: "42", page: "2" });

// Escape hatch for concrete paths (`usePathname()`), query strings or runtime-built routes:
routes.withLocale.unsafe("/users/42?tab=posts", "de"); // "/de/nutzer/42?tab=posts"
```

`RouteParams<"/users/[id]">` gives the params type of a pattern. Without `pathnames`, `withLocale` accepts any string, as before. Code that handles routes from any table (a locale switcher, `getSeoMetadata`) can take a `LocalizedRouteHelpers<Locale>`, which every route table is assignable to and which exposes `withLocale.unsafe`.

Details:

- Dynamic segments are `[id]`, `[...rest]` (catch-all, last segment only), `[[...rest]]` (optional catch-all, last segment only; omitted from the URL when it has no value) and `:id`.
- A route that has no entry for a locale in its `Partial<Record<locale, string>>` is not available in that locale: `getAvailableLocales` omits it, and `hreflang` output skips it.
- **A dynamic segment with no value throws** (`Missing route param "id" ...`). Pass `params` for template paths such as `/users/[id]`, or pass a concrete path such as `/users/42` to `withLocale.unsafe`.
- Paths are normalized defensively: control characters are stripped and leading slashes and backslashes are collapsed so `//evil.com` style input cannot become a protocol-relative URL.
- `build` is an alias of `withLocale`.

## `hreflang` metadata

`getSeoMetadata` returns the canonical URL, the alternates, a `languages` map in the shape Next.js `alternates.languages` expects, and OpenGraph locale fields.

```ts
import { defineLocalizedRoutes, getSeoMetadata } from "@typedintl/core/seo";

const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
  pathnames: { "/about": { en: "/about", de: "/ueber-uns" } },
});

const seo = getSeoMetadata({
  origin: "https://example.com",
  locale: "de",
  pathname: "/about",
  routes,
});

seo.canonical; // "https://example.com/de/ueber-uns"
seo.languages; // { en: "https://example.com/about", de: "https://example.com/de/ueber-uns", "x-default": "https://example.com/about" }
seo.alternates; // [{ hreflang: "en", href: ... }, { hreflang: "de", href: ... }, { hreflang: "x-default", href: ... }]
seo.openGraph; // { locale: "de", alternateLocale: ["en"] }
```

- `x-default` is emitted only when the page exists in the default locale.
- A locale whose URL another locale shares (`prefixMode: "never"` without localized pathnames) gets no alternate: one URL cannot be the page in two languages.
- A path in `origin` is kept as the base path of every URL: `origin: "https://example.com/shop"` gives `https://example.com/shop/de/ueber-uns`.
- `availableLocales` narrows the alternates (intersected with what the route supports), for example when a translation is not published yet. `params` fills dynamic segments.
- OpenGraph locales convert `en-US` to `en_US`.
- The origin is validated: a path that would escape the origin (such as `//evil.com`) falls back to the origin root, so crafted input cannot produce an off-site canonical URL.

## Sitemaps

`getSitemapEntries` yields one entry per localized URL, deduplicated by URL, each listing its translations in `alternates.languages` (with `x-default`). The entries have the shape of Next.js `MetadataRoute.Sitemap` items, so `app/sitemap.ts` returns them as they are and Next.js renders the alternates as `<xhtml:link>`. `lastModified`, `changeFrequency` and `priority` fill the matching sitemap fields, with one value for every entry or a function of `{ routeKey, params, locale }`.

```ts
import { defineLocalizedRoutes, getSitemapEntries } from "@typedintl/core/seo";

const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
  pathnames: {
    "/": "/",
    "/about": { en: "/about", de: "/ueber-uns" },
    "/users/[id]": "/users/[id]",
  },
});

const entries = getSitemapEntries({
  origin: "https://example.com",
  routes,
  dynamicParams: { "/users/[id]": [{ id: "1" }, { id: "2" }] },
  lastModified: new Date("2026-12-01"),
  changeFrequency: ({ routeKey }) => (routeKey === "/" ? "daily" : "weekly"),
});

// Dynamic routes are skipped unless you supply param sets via `dynamicParams`.
console.log(entries.map((entry) => entry.url));
// ["https://example.com/", "https://example.com/de", "https://example.com/about", "https://example.com/de/ueber-uns",
//  "https://example.com/users/1", "https://example.com/de/users/1", "https://example.com/users/2", "https://example.com/de/users/2"]
```

Use `paths` to include only some route keys. In Next.js, return the entries from `app/sitemap.ts` ([Next.js guide](Integrating-with-Next.js#7-seo)); elsewhere, write `url` as `<loc>` and each `alternates.languages` pair as `<xhtml:link rel="alternate" hreflang href>`.
