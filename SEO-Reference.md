Localized route tables, `hreflang` metadata, sitemap entries, `lang`/`dir` values, locale names and the locale of a path. Pure functions with no framework dependency. Guide: [Locale detection and routing](Locale-Detection-and-Routing#localized-routes).

```ts
import {
  defineLocalizedRoutes,
  getSeoMetadata,
  getSitemapEntries,
  getLocaleInfo,
  getLocaleName,
  pathLocale,
} from "@typedintl/core/seo";
```

## `defineLocalizedRoutes(config)`

```typescript
function defineLocalizedRoutes<const TLocale extends string, const TPathnames>(
  config: DefineLocalizedRoutesConfig<TLocale, TPathnames>,
): LocalizedRoutes<TLocale, TPathnames>;
```

| Option          | Type                                               | Default  | Description                                                                                                                                                                                                                                |
| --------------- | -------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `locales`       | `readonly TLocale[]`                               | required | Supported locales.                                                                                                                                                                                                                         |
| `defaultLocale` | `TLocale`                                          | required | Locale used when a path carries no locale prefix.                                                                                                                                                                                          |
| `prefixMode`    | `"as-needed" \| "always" \| "never"`               | required | `"as-needed"` omits the prefix for the default locale, `"always"` adds it everywhere, `"never"` never adds one.                                                                                                                            |
| `pathnames`     | `Record<string, string \| Record<locale, string>>` | `{}`     | Canonical route keys mapped to one pathname for every locale or a per-locale map: `{ "/about": { de: "/ueber-uns" } }`. Dynamic segments are `[id]`, `[...rest]`, `[[...rest]]` (optional catch-all) or `:id`.                             |
| `trailingSlash` | `boolean`                                          | `false`  | End localized URLs other than `/` with a slash (`/de/ueber-uns/`). Set it to the app's own setting (Next.js `trailingSlash`) so the proxy, links and SEO URLs agree with the framework's redirect. Matching accepts both forms either way. |

Route tables hold paths without a base path. Next.js adds its `basePath` to links and the router itself, the proxy keeps it on every URL it builds, and the SEO helpers take it from the path of `origin` (`"https://example.com/shop"`).

### `LocalizedRoutes`

| Member                                                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `locales`, `defaultLocale`, `prefixMode`, `trailingSlash`, `pathnames` | The configuration.                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `withLocale(pathname, locale, params?)`                                | Localize a route key for `locale`. With a route table, `pathname` must be one of its keys and `params` must match its dynamic segments (values are URI-encoded; `.` and `..` throw). The result is always a path on this site, so it is safe to redirect to. Alias: `build`.                                                                                                                                                                                                                                                       |
| `withLocale.unsafe(pathname, locale, params?)`                         | Unchecked form for concrete or runtime-built paths (the current `usePathname()`); keeps any `?query` or `#hash`, with control characters stripped and quotes, `<`, `>`, `` ` ``, `{`, `}`, spaces and non-ASCII percent-encoded (`&`, `=` and `%XX` stay).                                                                                                                                                                                                                                                                                                                                           |
| `localizeHref(href, locale, params?)`                                  | The href for a link: an outside link (`http://`, `https://`, `mailto:`, `tel:`) is returned as it is, any other href is localized as `withLocale.unsafe` does (`javascript:` and `//host` become paths). For link lists that mix the site's pages and other sites. Its output can be another site, so never redirect to it with a visitor's input.                                                                                                       |
| `withoutLocale(pathname)`                                              | Convert a localized pathname (with or without prefix) back to its canonical form, keeping any `?query` or `#hash`. An absolute `http(s)` URL keeps its origin (`https://example.com/de/ueber-uns` gives `https://example.com/about`), so redirect to `withLocale(...)`, never to `withoutLocale` of a URL a visitor gave. An empty href, or a `?query` or `#hash` alone, is returned as it is.                                                               |
| `match(pathname)`                                                      | Match a request pathname: `{ locale, pathname, routeKey, params, localeSource }`. Percent-encoded and raw pathnames match alike (`/de/%C3%BCber-uns` and `/de/über-uns`), and a run of slashes reads as one, as in `withLocale` and `withoutLocale`. Every pathname matches; an unknown one is its own canonical pathname. `localeSource` says what in the URL named `locale`: `"prefix"` (`/de/...`), `"pathname"` (a pathname only that locale uses, `/ueber-uns`) or `"none"` (then `locale` is the default locale, or the first locale whose pathname matched). In `"always"` mode a URL with `"none"` is not a page URL. |
| `getAvailableLocales(pathname)`                                        | Locales that have a pathname for the route (all of them for a shared pathname).                                                                                                                                                                                                                                                                                                                                                                            |

```ts
import { defineLocalizedRoutes } from "@typedintl/core/seo";

const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
  pathnames: {
    "/": "/",
    "/about": { en: "/about", de: "/ueber-uns" },
    "/blog/[slug]": "/blog/[slug]",
  },
});

routes.withLocale("/about", "de"); // "/de/ueber-uns"
routes.withLocale("/about", "en"); // "/about"
routes.withLocale("/blog/[slug]", "de", { slug: "hello" }); // "/de/blog/hello"
routes.withLocale.unsafe("/blog/x?page=2", "de"); // "/de/blog/x?page=2"
routes.localizeHref("/about", "de"); // "/de/ueber-uns"
routes.localizeHref("https://docs.example.com", "de"); // "https://docs.example.com"
routes.withoutLocale("/de/ueber-uns"); // "/about"
routes.match("/de/ueber-uns"); // { locale: "de", pathname: "/about", routeKey: "/about", params: {}, localeSource: "prefix" }
routes.match("/ueber-uns"); // { locale: "de", pathname: "/about", ..., localeSource: "pathname" }
routes.match("/blog/hello"); // { locale: "en", pathname: "/blog/hello", routeKey: "/blog/[slug]", params: { slug: "hello" }, localeSource: "none" }
```

Types exported alongside: `LocalizedRouteHelpers` (what any route table is assignable to, so a locale switcher can accept any; a hand-written object typed as it needs every member, `localizeHref` included), `LocalizeFn`, `UnsafeLocalize`, `LocalizedRouteMatch`, `PathnameEntry`, `PrefixMode`, `RouteKey`, `RouteParams`, `RouteParamValues`, `RouteParamsArgs`, `DefineLocalizedRoutesConfig`.

## `getSeoMetadata(options)`

```typescript
function getSeoMetadata<TLocale extends string>(
  options: GetSeoMetadataOptions<TLocale>,
): SeoMetadata;
```

Canonical URL, `hreflang` alternates (with `x-default` only when the page exists in the default locale) and OpenGraph locales for one page. A locale whose URL another locale shares (`prefixMode: "never"` without localized pathnames) gets no alternate, since one URL cannot be the page in two languages. URLs follow the route table's `trailingSlash`.

| Option             | Type                             | Default                        | Description                                                                                                                                                 |
| ------------------ | -------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `origin`           | `string`                         | required                       | Site origin, e.g. `"https://example.com"`. A path is kept as the base path of every URL (`"https://example.com/shop"` for a Next.js `basePath` of `/shop`). |
| `locale`           | `TLocale`                        | required                       | Locale of the current page.                                                                                                                                 |
| `pathname`         | `string`                         | required                       | Canonical or localized pathname of the current page.                                                                                                        |
| `routes`           | `LocalizedRouteHelpers<TLocale>` | required                       | The result of `defineLocalizedRoutes` (any route table).                                                                                                    |
| `availableLocales` | `readonly TLocale[]`             | all locales the route supports | Restrict alternates to these locales.                                                                                                                       |
| `params`           | `Record<string, string>`         | none                           | Values for dynamic route segments.                                                                                                                          |

Returns `{ canonical, alternates, languages, openGraph }`: `alternates` is `{ hreflang, href }[]`, `languages` is the same as a `{ hreflang: href }` map (the shape Next.js `alternates.languages` expects), and `openGraph` is `{ locale: "de_DE", alternateLocale: ["en_US"] }`. OpenGraph locales are Open Graph's `language_TERRITORY` form: a locale without a region gets its likely territory (`en` is `en_US`, `th` is `th_TH`, `zh-Hant` is `zh_TW`), Arabic is `ar_AR` as Open Graph's locale list names it, and `und` gets no territory.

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
seo.openGraph; // { locale: "de_DE", alternateLocale: ["en_US"] }
```

## `getSitemapEntries(options)`

```typescript
function getSitemapEntries<TLocale extends string>(
  options: GetSitemapEntriesOptions<TLocale>,
): SitemapEntry[];
```

One entry per localized URL, de-duplicated by URL, each listing its translations as `hreflang` alternates. The entries have the shape of Next.js `MetadataRoute.Sitemap` items, so `app/sitemap.ts` can return them as they are; Next.js renders the alternates as `<xhtml:link rel="alternate">`.

| Option            | Type                                                    | Default                         | Description                                                                          |
| ----------------- | ------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------ |
| `origin`          | `string`                                                | required                        | Site origin; a path is kept as the base path of every URL.                           |
| `routes`          | route helpers with `pathnames`                          | required                        | Result of `defineLocalizedRoutes`.                                                   |
| `paths`           | `readonly string[]`                                     | `Object.keys(routes.pathnames)` | Route keys to include.                                                               |
| `dynamicParams`   | `Record<string, readonly Record<string, string>[]>`     | none                            | One param set per page for dynamic routes. Dynamic routes without a set are skipped. |
| `lastModified`    | `Date \| string`, or a function of the page             | none                            | `<lastmod>` of each entry.                                                           |
| `changeFrequency` | `"always" \| "hourly" \| ... \| "never"`, or a function | none                            | `<changefreq>` of each entry.                                                        |
| `priority`        | `number` (0 to 1), or a function                        | none                            | `<priority>` of each entry.                                                          |

The function form receives `{ routeKey, params, locale }` (a `SitemapPage`) and returns the value, or `undefined` to leave the field out of that entry.

An entry is `{ url, locale, pathname, alternates: { languages: { [hreflang]: url } }, lastModified?, changeFrequency?, priority? }`. `languages` includes `x-default` when the page exists in the default locale, and leaves out locales that share a URL, as in `getSeoMetadata`. `locale` and `pathname` are extra fields Next.js ignores.

```ts
import { defineLocalizedRoutes, getSitemapEntries } from "@typedintl/core/seo";

const routes = defineLocalizedRoutes({
  locales: ["en", "de"],
  defaultLocale: "en",
  prefixMode: "as-needed",
  pathnames: {
    "/about": { en: "/about", de: "/ueber-uns" },
    "/blog/[slug]": "/blog/[slug]",
  },
});

const entries = getSitemapEntries({
  origin: "https://example.com",
  routes,
  dynamicParams: { "/blog/[slug]": [{ slug: "hello" }] },
  changeFrequency: "weekly",
  priority: ({ routeKey }) => (routeKey === "/about" ? 0.8 : undefined),
});
entries.map((entry) => entry.url);
// ["https://example.com/about", "https://example.com/de/ueber-uns", "https://example.com/blog/hello", "https://example.com/de/blog/hello"]
entries[0]?.alternates.languages;
// { en: "https://example.com/about", de: "https://example.com/de/ueber-uns", "x-default": "https://example.com/about" }
```

Types exported alongside: `SitemapEntry`, `SitemapPage`, `SitemapField`, `SitemapChangeFrequency`, `GetSitemapEntriesOptions`, `GetSeoMetadataOptions`, `SeoMetadata`, `HreflangAlternate`, `OpenGraphLocaleMetadata`.

## `getLocaleInfo(locale)`

```typescript
function getLocaleInfo(locale: string): { lang: string; dir: "ltr" | "rtl" };
```

The canonical tag for the `lang` attribute and the text direction for `dir`, using `Intl.Locale#getTextInfo()` with a fallback table of right-to-left scripts and languages. Never throws on an invalid tag.

```ts
import { getLocaleInfo } from "@typedintl/core/seo";

getLocaleInfo("ar-EG"); // { lang: "ar-EG", dir: "rtl" }
getLocaleInfo("en"); // { lang: "en", dir: "ltr" }
```

Types exported alongside: `LocaleInfo`, `TextDirection`.

## `getLocaleName(locale, inLocale?)`

```typescript
function getLocaleName(locale: string, inLocale?: string): string | undefined;
```

A locale's name in its own language, for a language switcher, or in `inLocale` when given, from `Intl.DisplayNames` with the first letter upper-cased as a menu entry starts. A regional Chinese locale is named by its script when CLDR has a name for that form and the region is the script's own (`zh-TW` is `繁體中文`, `zh-CN` is `简体中文`); `zh-HK`, `zh-SG` and every other language keep the name `Intl.DisplayNames` gives. Indonesian and Malay are named in their own language as Bahasa Indonesia and Bahasa Melayu (where `Intl` gives the bare "Indonesia" and "Melayu"), and the legacy `in` reads as `id`: `id-ID` is "Bahasa Indonesia (Indonesia)" and `ms-MY` is "Bahasa Melayu (Malaysia)". Names in another language are `Intl`'s. `undefined` for a tag `Intl.DisplayNames` rejects or has no name for.

```ts
import { getLocaleName } from "@typedintl/core/seo";

getLocaleName("de"); // "Deutsch"
getLocaleName("th"); // "ไทย"
getLocaleName("ja", "en"); // "Japanese"
getLocaleName("zh-TW"); // "繁體中文"
getLocaleName("id"); // "Bahasa Indonesia"
getLocaleName("ms"); // "Bahasa Melayu"
```

## `pathLocale(pathname, options)`

```typescript
function pathLocale<const TLocale extends string>(
  pathname: string,
  options: { locales: readonly TLocale[]; basePath?: string },
): TLocale | undefined;
```

The locale a pathname's first segment after `basePath` names, read as the server's routing reads it: ignoring case, with escapes of unreserved characters decoded (`/TH/x` and `/%74h/x` are `th`), and an alias tag as the tag it stands for (`/iw` is `he`). `undefined` when the segment names no locale or the path is outside the base path; a `?query` or `#hash` is ignored. It needs no route table and no server code, so it is small and browser-safe: use it for the locale a shell, an error page or a link is drawn in. Options type: `PathLocaleOptions`.

```ts
import { pathLocale } from "@typedintl/core/seo";

const locales = ["en", "th"] as const;

pathLocale("/admin/th/courses", { locales, basePath: "/admin" }); // "th"
pathLocale("/TH/courses", { locales }); // "th"
pathLocale("/courses", { locales }) ?? "en"; // "en"
```

## Related

- [`@typedintl/core/server`](Server-Reference): detection and `Vary` headers
- [Next.js](Integrating-with-Next.js#7-seo): metadata and sitemaps in the App Router
