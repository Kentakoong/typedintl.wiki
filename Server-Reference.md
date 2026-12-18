Locale detection and request-scoped locale for servers, edge handlers and middleware. Built on the standard `Request`, `Response` and `Headers` classes, so it works in Node, Bun, Deno and Workers. `runWithLocale` and `createLocaleMiddleware` use `AsyncLocalStorage`, so they need a runtime that provides it. Guides: [Locale detection and routing](Locale-Detection-and-Routing), [Node servers](Integrating-with-Node-Servers).

```ts
import {
  detectLocale,
  detectLocaleDetails,
  createLocaleMiddleware,
  runWithLocale,
  getRequestLocale,
  createVaryHeader,
  applyVaryHeader,
  parseAcceptLanguage,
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

Pick the best supported locale for a request. The result is always one of `config.locales`. The priority chain is `preferred`, then the first path segment, then the cookie, then `Accept-Language`, then `defaultLocale`. `detectLocaleDetails` also reports which step won (`source`: `"preferred" | "path" | "cookie" | "accept-language" | "default"`), which is useful for deciding whether to persist a cookie.

| Option                 | Type                 | Default                   | Description                                                                  |
| ---------------------- | -------------------- | ------------------------- | ---------------------------------------------------------------------------- |
| `locales`              | `readonly TLocale[]` | required                  | Supported locales.                                                           |
| `defaultLocale`        | `TLocale`            | required                  | Returned when nothing else matches; must be one of `locales`.                |
| `preferred`            | `string \| null`     | none                      | Explicit user choice (account settings); checked first.                      |
| `cookieName`           | `string`             | `"locale"`                | Name of the cookie holding the locale.                                       |
| `pathname`             | `string`             | parsed from `request.url` | Pathname to inspect instead.                                                 |
| `ignorePath`           | `boolean`            | `false`                   | Skip detection from the first path segment (use with `prefixMode: "never"`). |
| `ignoreCookie`         | `boolean`            | `false`                   | Skip detection from the cookie.                                              |
| `ignoreAcceptLanguage` | `boolean`            | `false`                   | Skip detection from the `Accept-Language` header.                            |

The path step reads the first segment and matches it exactly (case-insensitively) against `locales`: `/fr/about` and `/FR` name `fr`, `/fr-route` and `/french` name nothing. Matching for the cookie and `Accept-Language` is RFC 4647 style: exact, then progressively shorter tags, then the closest supported locale with the same language and likely script. It never crosses scripts: `zh-TW` matches a supported `zh-Hant` but never `zh` or `zh-Hans`. The header is capped at 4096 characters and 32 entries. See the decision record.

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
| `canonicalizeLocale(locale)`       | `(locale: string) => string \| undefined`                        | Normalize casing (`"EN-us"` becomes `"en-US"`); `undefined` for an invalid tag, `"*"` or `_` separators.                                                               |
| `isValidLocale(value, supported?)` | `(value: unknown, supported?: readonly string[]) => boolean`     | Whether `value` is a valid BCP 47 tag and, when `supported` is given, exactly one of them (case-sensitive). With a literal list it narrows the type.                   |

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

A Web-standard wrapper: detect the locale, run `next` inside `runWithLocale`, then add response headers. `config` is a [`DetectLocaleConfig`](#detectlocalerequest-config-and-detectlocaledetailsrequest-config) plus:

| Option       | Type                                | Default | Description                                                                                                                                                                                                                                                                                |
| ------------ | ----------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `vary`       | `boolean \| VaryHeaderOptions`      | `true`  | Add a CDN-safe `Vary` header when the locale was negotiated (cookie, `Accept-Language` or the default), not when the path named it. It lists `Accept-Language` and `Cookie` minus the ones `ignoreAcceptLanguage` / `ignoreCookie` exclude; pass options to customize, `false` to disable. |
| `setCookie`  | `boolean \| SetLocaleCookieOptions` | `false` | Persist the detected locale in a `Set-Cookie` header.                                                                                                                                                                                                                                      |
| `headerName` | `string`                            | none    | Response header that receives the detected locale (e.g. `"Content-Language"`).                                                                                                                                                                                                             |

#### `SetLocaleCookieOptions`

The locale cookie's attributes, shared by `createLocaleMiddleware`, the Hono middleware and the Next.js [`createProxy`](Next.js-Reference#createproxyi18n-options).

| Option     | Type                          | Default                         | Description                                                                   |
| ---------- | ----------------------------- | ------------------------------- | ----------------------------------------------------------------------------- |
| `name`     | `string`                      | `config.cookieName ?? "locale"` | Cookie name.                                                                  |
| `path`     | `string`                      | `"/"`                           | Cookie `Path`.                                                                |
| `domain`   | `string`                      | host-only cookie                | Cookie `Domain`, e.g. `".example.com"` to share the locale across subdomains. |
| `maxAge`   | `number`                      | session cookie                  | Lifetime in seconds (truncated to an integer).                                |
| `sameSite` | `"Lax" \| "Strict" \| "None"` | `"Lax"`                         | `SameSite` attribute.                                                         |
| `httpOnly` | `boolean`                     | `false`                         | Add `HttpOnly`.                                                               |
| `secure`   | `boolean`                     | `false`                         | Add `Secure`.                                                                 |

A name, path or domain that is not valid in a cookie, or a `maxAge` that is not a safe integer, throws a `TypeError` instead of writing a broken header.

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
// body "locale: fr"; headers: content-language: fr, set-cookie: locale=fr; ...
// No Vary: the path named the locale. A request for "/" with Accept-Language: fr gets
// vary: Accept-Language, Cookie as well.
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

`i18nMiddleware(i18n, options?)` is the Hono equivalent of `createLocaleMiddleware` for a `defineI18n()` result. It detects the locale (`?lang=`, then the `locale` cookie, then `Accept-Language`, then the default), sets `c.var.locale`, `c.var.intl` (`await i18n.preload(locale)`: the cached `forLocale(locale)` with its catalog loaded) and `c.var.t`, runs the rest of the request inside `runWithLocale`, and adds `Vary`, `Content-Language` and, for an explicit `?lang=` choice, a `Set-Cookie`. The headers are added even when a handler (or a throwing `app.notFound`) throws: Hono copies them onto the response `app.onError` returns.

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
| `queryParam` | `"lang"`                               | Query parameter carrying an explicit choice; `false` ignores the query.                                  |
| `cookie`     | `{ name: "locale", maxAge: 31536000 }` | Cookie name or [`SetLocaleCookieOptions`](#setlocalecookieoptions); `false` neither reads nor writes it. |
| `path`       | `false`                                | Also detect from the first path segment.                                                                 |
| `vary`       | `true`                                 | Add `Vary: Accept-Language, Cookie`.                                                                     |

Hono is not a dependency: the middleware is typed against the part of Hono's `Context` it uses, which Hono's `Context` matches when the app is typed with `I18nEnv<typeof i18n>`.

## `matchLocale(preferred, locales, defaultLocale)`

Negotiates a list of preferred tags (best first, such as `navigator.languages`) with the same rules as `Accept-Language` detection, and returns the best supported locale or `undefined`. `defineI18n().ready()` uses it in the browser.

## Related

- [`@typedintl/core/seo`](SEO-Reference): localized routes, `hreflang` and sitemaps
- [Next.js](Integrating-with-Next.js#3-detect-the-locale-in-the-proxy): detection in the proxy
