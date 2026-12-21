This guide covers how to pick the locale of a request, tell caches about it, build localized URLs and publish `hreflang` metadata and sitemaps. Framework wiring is in the integration guides: [Next.js App Router](Integrating-with-Next.js), [TanStack Start](Integrating-with-TanStack-Start), [React with Vite](Integrating-with-React-and-Vite) and [Node servers](Integrating-with-Node-Servers).

Two framework-independent subpaths cover everything between an incoming request and a localized page:

- `@typedintl/core/server` detects the locale of a Web-standard `Request`, redirects a page to the URL that names its locale, builds `Vary` and cookie headers, and carries the locale through async code.
- `@typedintl/core/seo` builds localized route tables, `hreflang` metadata and sitemap entries, names locales and reads the locale of a path.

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
2. **`path`**: the first path segment after `basePath` (default: the site root), when it is exactly one of `locales` (case-insensitively): `/fr/about` gives `fr`, `/fr-route`, `/french` and `/en_US` give nothing. With `basePath: "/admin"`, `/admin/fr/about` gives `fr` and a path outside `/admin` gives nothing. Disable with `ignorePath`.
3. **`cookie`**: the cookie named `cookieName` (default `"locale"`). Disable with `ignoreCookie`.
4. **`accept-language`**: the `Accept-Language` header. Disable with `ignoreAcceptLanguage`.
5. **`default`**: `defaultLocale`.

Other options: `pathname` replaces the pathname parsed from `request.url`.

### How matching works

Matching is done by an in-house RFC 4647 style matcher, not by a general-purpose negotiation library:

- Tags are canonicalized (`EN-us` becomes `en-US`), and `_` reads as `-` in `preferred`, the cookie and `Accept-Language` (`th_TH` is `th-TH`, `FR_ca` matches `fr`), as a Unicode locale identifier allows. A path segment stays strict: `/en_US` is a page, not `en-US`. Invalid tags and `*` are ignored.
- Lookup tries the exact tag, then progressively shorter tags (`fr-CA` then `fr`).
- It **never crosses scripts**. A request for `zh-TW` (Traditional) does not match a supported `zh` or `zh-Hans` (Simplified), and `sr-Latn` does not match `sr-Cyrl`. The script is inferred with `Intl.Locale#maximize`, so `zh-TW` is Hant and `zh-CN` is Hans.
- A bare language after a tag of the same language reads in that tag's script. Browsers send `zh-TW,zh;q=0.9`: that `zh` means Traditional Chinese, so it picks a `zh-TW`, `zh-HK` or `zh-Hant` locale when the app has one and otherwise moves on to the next language or the default, never to `zh-CN`. The same holds for every language written in more than one script (`sr-Latn,sr` never picks a Cyrillic `sr`). To serve those visitors Chinese, add a Traditional Chinese locale. `matchLocale` and `ready()` (`navigator.languages`) apply the same rules.
- Escapes of unreserved characters in the path are decoded before the locale segment, the base path and `ignoredPaths` are matched (RFC 3986: `/%74h/x` is `/th/x`); an encoded `%2F` never becomes a separator.
- Within the same language and script, the closest supported locale wins, preferring the same region, then your default locale, then declaration order.
- `Accept-Language` is parsed with `q` values (`q=0` is dropped), capped at 4096 characters and 32 entries, and results are cached per header string.

Helpers for your own code: `parseAcceptLanguage(header)`, `canonicalizeLocale(tag, options?)`, `matchLocale(preferred, locales, defaultLocale, options?)` and `isValidLocale(value, supported?)`. `matchLocale` and `canonicalizeLocale` are in `@typedintl/core` too, for browser code, and take `{ strict: true }` to validate a stored or sent preference instead of negotiating a header: an alias (`tha`), a private-use tag (`en-x-foo`) or a script that does not fit the region (`zh-Hans-TW`) matches nothing, while a tag written exactly as a supported locale always matches. See [`matchLocale`](Server-Reference#matchlocalepreferred-locales-defaultlocale-options).

`isValidLocale(value)` checks that `value` is a well-formed BCP 47 tag written with `-` (`"en_US"` fails). With a `supported` list it also checks that `value` is exactly one of them (`"FR"` is not `"fr"`), and narrows `value` to that union, so it is safe to pass on to `setLocale`. A `string` that fails the check stays a `string`. Use `detectLocale` when you want case-insensitive negotiation instead.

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

`createLocaleMiddleware` detects the locale, runs your handler inside `runWithLocale`, and adds `Vary` (when the locale was negotiated), an optional locale response header and an optional `Set-Cookie`. With `redirect` it also sends a page whose URL does not name its locale to the URL that does:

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
| `setCookie`  | `false` | Persist the detected locale, only when it differs from the request's cookie and never for a locale the path named. Options: `name`, `path` (`/`), `domain` (host-only), `maxAge` (session cookie), `sameSite` (`Lax`; `"None"` needs `secure: true`), `httpOnly` (`false`), `secure` (`false`).               |
| `headerName` | none    | Response header that receives the locale.                                                                                                                                                                                                                                                                       |
| `preferred`  | none    | The user's own choice, checked first: a locale, or a function of the request (it may be async, to read the session). Not called for a request routing leaves alone; one that throws, rejects or returns something other than a string is logged and ignored.                                                  |
| `basePath`   | `""`    | Path the app is served under (`"/admin"`): the locale is the first segment after it, and redirects keep it. A request outside it is never redirected.                                                                                                                                                           |
| `redirect`   | `false` | Redirect a `GET` or `HEAD` page request whose path does not name its locale exactly (`/courses` to `/th/courses`, `/TH/courses` to `/th/courses`), keeping the query. `Location` is a path on the request's origin. A redirect that depends on the visitor (cookie, `Accept-Language`, `preferred`, default) is a `307` with `Cache-Control: no-store` and `Vary`; one that only fixes the case of the segment is a `308`; an escaped spelling (`/%65n/x`) gets a `308` to the plain one with `Cache-Control: private`. |
| `ignoredPaths` | `[]`  | Prefixes never redirected and for which `preferred` is not called, matched ignoring case after the base path and locale segment (`"/api"` covers `/th/API/users`, not `/apis`). Files (`/favicon.ico`, `/assets/app.js`, `/.well-known/...`) are skipped without being listed; a page path with a dot (`/users/john.doe`) is still redirected. A function `(pathname) => boolean` decides alone. |
| `trailingSlash` | `false` | End redirect URLs with a slash, as the app's router wants them.                                                                                                                                                                                                                                             |

It also accepts every detection option. The cookie is checked when the middleware is created: a name, path or domain that is not valid in a cookie, a `maxAge` that is not a safe integer, a `sameSite` other than `Lax`, `Strict` or `None`, or `sameSite: "None"` without `secure: true` throws a `TypeError` at setup, not on the first response. The Hono, TanStack Start and Next.js presets check their cookie the same way.

```ts
import { createLocaleMiddleware } from "@typedintl/core/server";

declare function readAccount(request: Request): Promise<{ language: string } | undefined>;

const routeLocale = createLocaleMiddleware({
  locales: ["en", "th"],
  defaultLocale: "en",
  basePath: "/admin",
  redirect: true,
  ignoredPaths: ["/api", "/health"],
  preferred: async (request) => (await readAccount(request))?.language ?? null,
});

export function adminHandler(request: Request): Promise<Response> {
  // GET /admin/courses -> 307 to /admin/th/courses for a visitor whose account or browser says th
  return routeLocale(request, (_req, locale) => new Response(`locale: ${locale}`));
}
```

`resolveLocaleRoute(request, config)` makes the same decision for a server that writes its own middleware: it returns the locale, its source, the path the app's routes see (`/courses` for `/admin/th/courses`), whether routing ignores the path, and the redirect to send ([Server reference](Server-Reference#resolvelocalerouterequest-config)). To persist a choice the middleware does not write (a server function that switches the locale, a sign-out), `serializeLocaleCookie(locale, options)` from `@typedintl/core` builds the same `Set-Cookie` value, and `serializeLocaleCookie(null, options)` deletes it.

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

## The locale in the browser

In a browser-rendered app, `defineI18n().ready()` picks the stored locale, else the best match for `navigator.languages`, else the default, and stores the locale it ends up in (never the default it shows while the first locale loads). `persist` chooses the storage ([Core reference](Core-Reference#definei18noptions)). With `persist: { storage: "cookie" }` it takes `key`, `maxAge`, `domain`, `path`, `secure` and `sameSite`, so the browser writes the same cookie the server reads, checked as the server checks it (in development). `initial: false` stores only the user's later changes, so a visitor who never picks a language keeps following the browser's.

`syncTabs(i18n, options?)` from `@typedintl/core/tabs` applies a locale the user picks in one tab to the site's other tabs, over a `BroadcastChannel`. It announces only the user's own changes (none before the page's first click or key press, so the locale `ready()` picks or the page is hydrated in never switches another tab) and never re-announces a locale it followed. Options: `name` (the channel, default `"locale"`; give each account its own when the locale belongs to an account), `announce` (`"changes"`, or `"manual"` to announce only through `announce(locale)`, for an app that saves the locale to an account first), `follow` (replaces the switch to an announced locale, for example to open the page's URL in that locale) and `onLoadError`. It returns `{ announce, close }`, and does nothing where `BroadcastChannel` is missing. `defineI18n` does not include it.

```ts
import { defineI18n } from "@typedintl/core";
import { syncTabs } from "@typedintl/core/tabs";

const i18n = defineI18n({
  messages: { hello: "Hello" },
  load: { de: { hello: "Hallo" } },
  persist: { storage: "cookie", secure: true, initial: false },
});

void i18n.ready(); // the stored locale, else the browser's, else the default
export const tabs = syncTabs(i18n); // tabs.close() stops it
```

## `lang` and `dir`

```ts
import { getLocaleInfo } from "@typedintl/core/seo";

getLocaleInfo("ar-EG"); // { lang: "ar-EG", dir: "rtl" }
getLocaleInfo("en"); // { lang: "en", dir: "ltr" }
```

Use it for `<html lang dir>`. It prefers `Intl.Locale#getTextInfo()` and falls back to a table of right-to-left scripts and languages. Invalid tags do not throw.

For a language switcher, `getLocaleName(locale, inLocale?)` names a locale in its own language, or in `inLocale`. `pathLocale(pathname, { locales, basePath })` reads the locale a path names as the server's routing does, with no route table or server code, for the shell or error page of a browser-rendered app.

```ts
import { getLocaleName, pathLocale } from "@typedintl/core/seo";

getLocaleName("de"); // "Deutsch"
getLocaleName("ja", "en"); // "Japanese"
getLocaleName("zh-TW"); // "繁體中文" (Chinese is named by its script)
pathLocale("/admin/th/courses", { locales: ["en", "th"], basePath: "/admin" }); // "th"
```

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

`RouteParams<"/users/[id]">` gives the params type of a pattern. Without `pathnames`, `withLocale` accepts any string. Code that handles routes from any table (a locale switcher, `getSeoMetadata`) can take a `LocalizedRouteHelpers<Locale>`, which every route table is assignable to and which exposes `withLocale.unsafe` and `localizeHref`.

For a link list that mixes the site's pages and other sites, `routes.localizeHref(href, locale)` returns an outside link (`http://`, `https://`, `mailto:`, `tel:`) as it is and localizes any other href as `withLocale.unsafe` does. Its output can be another site: build a redirect from a visitor's input with `withLocale` or `withLocale.unsafe`, which always return a path on this site.

```ts
import { defineLocalizedRoutes } from "@typedintl/core/seo";

const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
  pathnames: { "/about": { de: "/ueber-uns" } },
});

routes.localizeHref("/about", "de"); // "/de/ueber-uns"
routes.localizeHref("https://docs.example.com", "de"); // "https://docs.example.com"
```

Details:

- Dynamic segments are `[id]`, `[...rest]` (catch-all, last segment only), `[[...rest]]` (optional catch-all, last segment only; omitted from the URL when it has no value) and `:id`.
- A route that has no entry for a locale in its `Partial<Record<locale, string>>` is not available in that locale: `getAvailableLocales` omits it, and `hreflang` output skips it.
- **A dynamic segment with no value throws** (`Missing route param "id" ...`). Pass `params` for template paths such as `/users/[id]`, or pass a concrete path such as `/users/42` to `withLocale.unsafe`.
- Paths are normalized defensively: control characters are stripped, a run of slashes inside a path reads as one (`/a//b` is `/a/b`), and leading slashes and backslashes are collapsed so `//evil.com` style input cannot become a protocol-relative URL. `match()` and `withoutLocale` read percent-encoded and raw pathnames alike.
- `withoutLocale` keeps the origin of an absolute `http(s)` URL (`https://example.com/de/ueber-uns` gives `https://example.com/about`), so send a redirect to `withLocale(...)`, never to `withoutLocale` of a URL a visitor gave.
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
seo.openGraph; // { locale: "de_DE", alternateLocale: ["en_US"] }
```

- `x-default` is emitted only when the page exists in the default locale.
- A locale whose URL another locale shares (`prefixMode: "never"` without localized pathnames) gets no alternate: one URL cannot be the page in two languages.
- A path in `origin` is kept as the base path of every URL: `origin: "https://example.com/shop"` gives `https://example.com/shop/de/ueber-uns`.
- `availableLocales` narrows the alternates (intersected with what the route supports), for example when a translation is not published yet. `params` fills dynamic segments.
- OpenGraph locales use Open Graph's `language_TERRITORY` form: `en-US` is `en_US`, and a locale without a region gets its likely territory (`en` is `en_US`, `th` is `th_TH`, `zh-Hant` is `zh_TW`; Arabic is `ar_AR`).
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
