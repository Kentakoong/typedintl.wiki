Locale detection, locale redirects and request-scoped locale for servers, edge handlers and middleware. Built on the standard `Request`, `Response` and `Headers` classes, so it works in Node, Bun, Deno and Workers. `runWithLocale` and `createLocaleMiddleware` use `AsyncLocalStorage`, so they need a runtime that provides it. Guides: [Locale detection and routing](Locale-Detection-and-Routing), [Node servers](Integrating-with-Node-Servers).

```ts
import {
  detectLocale,
  detectLocaleDetails,
  resolveLocaleRoute,
  createLocaleMiddleware,
  runWithLocale,
  getRequestLocale,
  createVaryHeader,
  applyVaryHeader,
  parseAcceptLanguage,
  matchLocale,
  canonicalizeLocale,
  isValidLocale,
} from "@typedintl/core/server";
```

## Detection

### `detectLocale(request, config)` and `detectLocaleDetails(request, config)`

```typescript
function detectLocale<const TLocale extends string>(
  request: Request,
  config: DetectLocaleConfig<TLocale>,
): TLocale;
function detectLocaleDetails<const TLocale extends string>(
  request: Request,
  config: DetectLocaleConfig<TLocale>,
): { locale: TLocale; source: LocaleSource };
```

Pick the best supported locale for a request. The result is always one of `config.locales`. The priority chain is `preferred`, then the first path segment after `basePath`, then the cookie, then `Accept-Language`, then `defaultLocale`. `detectLocaleDetails` also reports which step won (`source`: `"preferred" | "path" | "cookie" | "accept-language" | "default"`), which is useful for deciding whether to persist a cookie.

| Option                 | Type                 | Default                   | Description                                                                  |
| ---------------------- | -------------------- | ------------------------- | ---------------------------------------------------------------------------- |
| `locales`              | `readonly TLocale[]` | required                  | Supported locales.                                                           |
| `defaultLocale`        | `TLocale`            | required                  | Returned when nothing else matches; must be one of `locales`.                |
| `preferred`            | `string \| null`     | none                      | Explicit user choice (account settings); checked first.                      |
| `cookieName`           | `string`             | `"locale"`                | Name of the cookie holding the locale.                                       |
| `pathname`             | `string`             | parsed from `request.url` | Pathname to inspect instead.                                                 |
| `basePath`             | `string`             | `""` (the site root)      | Path the app is served under (`"/admin"`): the locale is the first segment after it (`/admin/th/courses` names `th`), and a path outside it names none. |
| `ignorePath`           | `boolean`            | `false`                   | Skip detection from the first path segment (use with `prefixMode: "never"`). |
| `ignoreCookie`         | `boolean`            | `false`                   | Skip detection from the cookie.                                              |
| `ignoreAcceptLanguage` | `boolean`            | `false`                   | Skip detection from the `Accept-Language` header.                            |

The path step reads the first segment after `basePath` and matches it exactly (case-insensitively) against `locales`: `/fr/about` and `/FR` name `fr`, `/fr-route`, `/french` and `/en_US` name nothing. Escapes of unreserved characters are decoded first (RFC 3986: `/%66r/about` names `fr`); an encoded `%2F` never becomes a separator. Matching for `preferred`, the cookie and `Accept-Language` is RFC 4647 style: exact, then progressively shorter tags, then the closest supported locale with the same language and likely script. These values read `_` as `-` (`th_TH` is `th-TH`, `FR_ca` matches `fr`). Matching never crosses scripts: `zh-TW` matches a supported `zh-Hant` but never `zh` or `zh-Hans`, and a bare language after a tag of the same language reads in that tag's script, so the `zh-TW,zh;q=0.9` browsers send picks a Traditional Chinese locale or moves on, never `zh-CN`. The header is capped at 4096 characters and 32 entries. See the decision record.

```ts
import { detectLocaleDetails } from "@typedintl/core/server";

const config = { locales: ["en", "fr"], defaultLocale: "en" } as const;

detectLocaleDetails(new Request("https://example.com/fr/about"), config); // { locale: "fr", source: "path" }
detectLocaleDetails(
  new Request("https://example.com/", {
    headers: { "accept-language": "fr;q=0.8, en;q=0.5" },
  }),
  config,
);
// { locale: "fr", source: "accept-language" }
```

### Helpers

| Function                           | Signature                                                        | Description                                                                                                                                                            |
| ---------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `parseAcceptLanguage(header)`      | `(header: string \| null \| undefined) => AcceptLanguageEntry[]` | Parse an `Accept-Language` header into canonical `{ locale, quality }` entries, best first, ignoring `q=0` and invalid tags. Capped at 4096 characters and 32 entries. |
| `canonicalizeLocale(locale, options?)` | `(locale: string, options?: MatchLocaleOptions) => string \| undefined` | Normalize casing and read `_` as `-` (`"EN-us"` becomes `"en-US"`, `"th_TH"` becomes `"th-TH"`); `undefined` for an invalid tag, `"*"` or a tag over 64 characters. With `{ strict: true }`, also `undefined` for a tag that is not written the plain way (see [`matchLocale`](#matchlocalepreferred-locales-defaultlocale-options)). |
| `isValidLocale(value, supported?)` | `(value: unknown, supported?: readonly string[]) => boolean`     | Whether `value` is a valid BCP 47 tag written with `-` (`"en_US"` is not) and, when `supported` is given, exactly one of them (case-sensitive). With a literal list it narrows the type. |

### `resolveLocaleRoute(request, config)`

```typescript
function resolveLocaleRoute<const TLocale extends string>(
  request: Request,
  config: LocaleRouteConfig<TLocale>,
): LocaleRoute<TLocale>;
```

The routing decision `createLocaleMiddleware` makes, for any server. `config` is a [`DetectLocaleConfig`](#detectlocalerequest-config-and-detectlocaledetailsrequest-config) plus the routing options `redirect`, `ignoredPaths` and `trailingSlash` ([`LocaleRoutingOptions`](#createlocalemiddlewareconfig)). It returns `{ locale, source, pathname, ignored, redirect }`: `pathname` is the path without the base path and the locale segment (what the app's own routes see, `/courses` for `/admin/th/courses`), `ignored` says whether the request is outside `basePath`, a file or under `ignoredPaths`, and `redirect` is the `Response` to send when `redirect` is on and the path does not name the locale. With `redirect` on, the path is always read. Here `preferred` is a value: resolve an async one first.

```ts
import { resolveLocaleRoute } from "@typedintl/core/server";

const route = resolveLocaleRoute(
  new Request("https://example.com/admin/courses?page=2", {
    headers: { "accept-language": "th" },
  }),
  {
    locales: ["en", "th"],
    defaultLocale: "en",
    basePath: "/admin",
    redirect: true,
    ignoredPaths: ["/api"],
  },
);
route.locale; // "th"
route.pathname; // "/courses"
route.redirect?.status; // 307 (the locale came from Accept-Language)
route.redirect?.headers.get("location"); // "/admin/th/courses?page=2"
```

## Request scope

### `runWithLocale(locale, fn)` and `getRequestLocale()`

```typescript
function runWithLocale<const TLocale extends string, TResult>(
  locale: TLocale,
  fn: (locale: TLocale) => TResult,
): TResult;
function getRequestLocale(): string | undefined;
function getRequestLocale<const TLocale extends string>(
  locales: readonly TLocale[],
): TLocale | undefined;
```

`runWithLocale` runs `fn` in an isolated `AsyncLocalStorage` scope; code below it, however deep, reads the locale with `getRequestLocale()` without passing it as an argument. Outside a scope `getRequestLocale()` returns `undefined`. Pass the supported `locales` to get the value typed as that union (a stored locale that is not exactly one of them reads as `undefined`).

```ts
import { getRequestLocale, runWithLocale } from "@typedintl/core/server";

runWithLocale("fr", () => getRequestLocale(["en", "fr"])); // "fr"
getRequestLocale(); // undefined (outside any scope)
```

### `createLocaleMiddleware(config)`

```typescript
function createLocaleMiddleware<const TLocale extends string>(
  config: LocaleMiddlewareConfig<TLocale>,
): (
  request: Request,
  next: (request: Request, locale: TLocale) => Response | Promise<Response>,
) => Promise<Response>;
```

A Web-standard wrapper: detect the locale, run `next` inside `runWithLocale`, then add response headers. `config` is a [`DetectLocaleConfig`](#detectlocalerequest-config-and-detectlocaledetailsrequest-config) plus the options below. `basePath`, `redirect`, `ignoredPaths` and `trailingSlash` are the routing options (`LocaleRoutingOptions`), which the Hono and TanStack Start middleware and [`resolveLocaleRoute`](#resolvelocalerouterequest-config) take too; each is off by default.

| Option       | Type                                | Default | Description                                                                                                                                                                                                                                                                                |
| ------------ | ----------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `vary`       | `boolean \| VaryHeaderOptions`      | `true`  | Add a CDN-safe `Vary` header when the locale was negotiated (cookie, `Accept-Language` or the default), not when the path named it. It lists `Accept-Language` and `Cookie` minus the ones `ignoreAcceptLanguage` / `ignoreCookie` exclude; pass options to customize, `false` to disable. |
| `setCookie`  | `boolean \| SetLocaleCookieOptions` | `false` | Persist the detected locale in a `Set-Cookie` header, only when it differs from the cookie the request sent and never for a locale the path named. The options are checked when the middleware is created.                                                                                  |
| `headerName` | `string`                            | none    | Response header that receives the detected locale (e.g. `"Content-Language"`). An invalid header name throws a `TypeError` when the middleware is created.                                                                                                                                  |
| `preferred`  | `PreferredLocale`                   | none    | The user's own choice (an account's language), checked first: a value, or a function of the request that may be async. It is not called for a request routing leaves alone (outside `basePath`, a file, `ignoredPaths`). A function that throws, rejects or returns something other than a string is logged and ignored, so detection decides. |
| `redirect`   | `boolean`                           | `false` | Answer a `GET` or `HEAD` page request whose path does not name its locale exactly with a redirect to the URL that does (`/courses` to `/th/courses`, `/TH/courses` to `/th/courses`, `/admin/courses` to `/admin/th/courses` under a `basePath`), keeping the query; `next` is not called and the redirect carries the `Set-Cookie` the page would have. `Location` is a path on the request's origin, so a proxy that ends TLS cannot turn it into an `http:` URL. A redirect that depends on the visitor (cookie, `Accept-Language`, `preferred` or the default) is a `307` with `Cache-Control: no-store` and a `Vary` of the headers detection read; one that only fixes the case of the locale segment is a `308`; a locale segment or base path spelled with escapes (`/%65n/x`) gets a `308` to its plain spelling with `Cache-Control: private`. A request outside `basePath` is never redirected. |
| `ignoredPaths` | `readonly string[] \| ((pathname: string) => boolean)` | `[]` | Paths never redirected and for which `preferred` is not called, matched against the path without the base path and the locale segment. A prefix covers itself and everything under it, ignoring case (`"/api"` covers `/api/users` and `/th/API/users`, not `/apis`), with escapes of unreserved characters decoded. Files are skipped without being listed: a path ending in a static file's extension (`/favicon.ico`, `/robots.txt`, `/assets/app.js`, images, fonts, audio, video, archives, documents, `.html`, `.csv`, `.json`, `.xml`, `.map`, `.webmanifest`) or under `/.well-known/`. Any other dot belongs to a page (`/users/john.doe`). A function replaces both rules: it gets the decoded path and decides alone. |
| `trailingSlash` | `boolean`                        | `false` | End redirect URLs with a slash (`/th/courses/`), as the app's router wants them.                                                                                                                                                                                                            |

#### `SetLocaleCookieOptions`

The locale cookie's attributes, shared by `createLocaleMiddleware`, the Hono middleware and the Next.js [`createProxy`](Next.js-Reference#createproxyi18n-options).

| Option     | Type                          | Default                         | Description                                                                   |
| ---------- | ----------------------------- | ------------------------------- | ----------------------------------------------------------------------------- |
| `name`     | `string`                      | `config.cookieName ?? "locale"` | Cookie name.                                                                  |
| `path`     | `string`                      | `"/"`                           | Cookie `Path`.                                                                |
| `domain`   | `string`                      | host-only cookie                | Cookie `Domain`, e.g. `".example.com"` to share the locale across subdomains. |
| `maxAge`   | `number`                      | session cookie                  | Lifetime in seconds (truncated to an integer).                                |
| `sameSite` | `"Lax" \| "Strict" \| "None"` | `"Lax"`                         | `SameSite` attribute. `"None"` needs `secure: true`.                          |
| `httpOnly` | `boolean`                     | `false`                         | Add `HttpOnly`.                                                               |
| `secure`   | `boolean`                     | `false`                         | Add `Secure`. Off unless set, in every environment: pass `true` on an https site. |

The cookie is checked when `createLocaleMiddleware`, `i18nMiddleware` or `createProxy` is created, not on the first response that writes it. A name, path or domain that is not valid in a cookie, a `maxAge` that is not a safe integer, a `sameSite` other than `Lax`, `Strict` or `None` (case-sensitive), or `sameSite: "None"` without `secure: true` (browsers reject that cookie) throws a `TypeError` there. `serializeLocaleCookie(locale, options)` and `localeCookie(locale, options)` from `@typedintl/core` take the same options and checks, for a response the presets do not write (a server function that switches the locale); `null` deletes the cookie.

```ts
import { createLocaleMiddleware } from "@typedintl/core/server";

const withLocale = createLocaleMiddleware({
  locales: ["en", "fr"],
  defaultLocale: "en",
  headerName: "Content-Language",
  setCookie: { maxAge: 31_536_000 },
});

const response = await withLocale(
  new Request("https://example.com/fr"),
  (_request, locale) => new Response(`locale: ${locale}`),
);
// body "locale: fr"; headers: content-language: fr
// No Vary and no Set-Cookie: the path named the locale. A request for "/" with
// Accept-Language: fr also gets vary: Accept-Language, Cookie and set-cookie: locale=fr; ...
```

Only persist a cookie for an explicit choice in an app that lets users switch; otherwise a header-detected locale silently becomes sticky ([Node servers](Integrating-with-Node-Servers#common-pitfalls)).

## `Vary` headers

```typescript
function createVaryHeader(options?: VaryHeaderOptions): string;
function applyVaryHeader(
  headers: Headers,
  options?: VaryHeaderOptions,
): Headers;
```

Build (or apply to a `Headers` object) a `Vary` value that tells shared caches the response depends on the locale inputs. Existing tokens are merged and de-duplicated case-insensitively; `*` wins over everything.

| Option           | Type                | Default                                     | Description                          |
| ---------------- | ------------------- | ------------------------------------------- | ------------------------------------ |
| `acceptLanguage` | `boolean`           | `true`                                      | Include `Accept-Language`.           |
| `cookie`         | `boolean`           | `true`                                      | Include `Cookie`.                    |
| `existing`       | `string \| null`    | none (`applyVaryHeader`: the current value) | Existing `Vary` value to merge with. |
| `extra`          | `readonly string[]` | none                                        | Additional header names.             |

```ts
import { createVaryHeader } from "@typedintl/core/server";

createVaryHeader(); // "Accept-Language, Cookie"
createVaryHeader({ existing: "Origin", cookie: false, extra: ["X-Region"] }); // "Origin, Accept-Language, X-Region"
```

## `@typedintl/core/server/hono`

`i18nMiddleware(i18n, options?)` is the Hono equivalent of `createLocaleMiddleware` for a `defineI18n()` result. It detects the locale (`?lang=`, then `preferred`, then the first path segment when `path` or `redirect` is on, then the `locale` cookie, then `Accept-Language`, then the default), sets `c.var.locale`, `c.var.intl` (`await i18n.preload(locale)`: the cached `forLocale(locale)` with its catalog loaded) and `c.var.t`, runs the rest of the request inside `runWithLocale`, and adds `Vary` (not when the path named the locale), `Content-Language` and, for an explicit `?lang=` choice the cookie does not hold yet, a `Set-Cookie`. With `redirect`, a page request whose path does not name its locale gets the redirect instead, as with `createLocaleMiddleware`. The headers are added even when a handler (or a throwing `app.notFound`) throws: Hono copies them onto the response `app.onError` returns.

```ts
import { Hono } from "hono";
import { defineI18n } from "@typedintl/core";
import { i18nMiddleware, type I18nEnv } from "@typedintl/core/server/hono";

const i18n = defineI18n({
  messages: { hello: "Hello, {name}!" },
  load: { de: { hello: "Hallo, {name}!" } },
});

const app = new Hono<I18nEnv<typeof i18n>>();
app.use(i18nMiddleware(i18n));
app.get("/hello", (c) => c.text(c.var.t("hello", { name: "Ada" })));
```

| Option       | Default                                | Description                                                                                              |
| ------------ | -------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `queryParam` | `"lang"`                               | Query parameter carrying an explicit choice; `false` ignores the query. The choice is stored in the cookie and any site can link to `?lang=`, so set `false` where a cross-site link must not change a visitor's stored locale. |
| `cookie`     | `{ name: "locale", maxAge: 31536000 }` | Cookie name or [`SetLocaleCookieOptions`](#setlocalecookieoptions); `false` neither reads nor writes it. Checked when the middleware is created. |
| `path`       | `false`                                | Also detect from the first path segment after `basePath`. On with `redirect`.                            |
| `preferred`  | none                                   | `(request, context) => string \| null \| undefined`, or a promise of it: the user's own choice, checked after `?lang=`. Not called for a request routing leaves alone; one that throws or rejects is logged and ignored. `i18nMiddleware<Context<AppEnv>>(i18n, { preferred })` types the context. |
| `vary`       | `true`                                 | Add `Vary: Accept-Language, Cookie`, except when the path named the locale.                              |
| `basePath`, `redirect`, `ignoredPaths`, `trailingSlash` | `""`, `false`, `[]`, `false` | The [routing options](#createlocalemiddlewareconfig) of `createLocaleMiddleware`.           |

Hono is not a dependency: the middleware is typed against the part of Hono's `Context` it uses, which Hono's `Context` matches when the app is typed with `I18nEnv<typeof i18n>`.

## `matchLocale(preferred, locales, defaultLocale, options?)`

```typescript
function matchLocale<const TLocale extends string>(
  preferred: readonly string[],
  locales: readonly TLocale[],
  defaultLocale: NoInfer<TLocale>,
  options?: MatchLocaleOptions, // { strict?: boolean }
): TLocale | undefined;
```

Negotiates a list of preferred tags (best first, such as `navigator.languages`) with the same rules as `Accept-Language` detection, and returns the best supported locale or `undefined`: `_` reads as `-`, matching never crosses scripts, and a bare language after a tag of the same language reads in that tag's script (`["zh-TW", "zh"]` picks `zh-TW` or `zh-Hant`, never `zh-CN`). `defineI18n().ready()` applies the same rules to `navigator.languages` in the browser.

```ts
import { matchLocale } from "@typedintl/core/server";

matchLocale(["de-CH", "fr"], ["en", "de"], "en"); // "de"
matchLocale(["zh-TW", "zh"], ["en", "zh-CN"], "en"); // undefined
```

`{ strict: true }` validates a stored or sent preference (a cookie, a saved setting) instead of negotiating a header. A strict tag matches nothing when:

- its language is an alias of another code: the ISO 639-2 forms `tha` and `eng` (of `th` and `en`), the legacy `iw`, `in`, `ji`, `jw` and `mo`, and `tl` (`fil`);
- it carries a private-use subtag (`en-x-foo`);
- its script is not the one its language is written in in its region (`zh-Hans-TW`: Taiwan writes Traditional Chinese).

A tag written exactly as one of the supported `locales` always matches it first, so `sr-Latn-RS`, `uz-Cyrl-UZ` or `zh-Hant-MY` pass when they are in `locales`. Without the option, negotiation is unchanged. The same functions are exported from `@typedintl/core`, which is the entry for browser code.

```ts
import { matchLocale } from "@typedintl/core";

matchLocale(["tha"], ["th", "en"], "en", { strict: true }); // undefined: an alias
matchLocale(["th"], ["th", "en"], "en", { strict: true }); // "th"
matchLocale(["zh-Hans-TW"], ["zh-TW", "en"], "en", { strict: true }); // undefined
```

## Related

- [`@typedintl/core/seo`](SEO-Reference): localized routes, `hreflang` and sitemaps
- [Next.js](Integrating-with-Next.js#3-detect-the-locale-in-the-proxy): detection in the proxy
