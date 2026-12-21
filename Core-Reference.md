The core entry point: create an isolated, typed translation instance. It has no dependency on React, Node or the DOM. Guides: [Getting started](Getting-Started), [Type safety](Type-Safety), [Organizing translations](Organizing-Translations).

```ts
import {
  composeCatalogs,
  catalogFromGlob,
  createIntl,
  createMissingReporter,
  defaultWords,
  defineI18n,
  defineMessages,
  escapingSyntax,
  glob,
  lazyMessages,
  localeCookie,
  matchLocale,
  canonicalizeLocale,
  messagesOf,
  msg,
  relayMisses,
  serializeLocaleCookie,
  simpleSyntax,
  trustedCatalog,
  variableList,
  TYPEDINTL_VERSION,
  type AssertLocales,
  type IntlOf,
  type LocaleOf,
  type LocaleShape,
  type MatchLocaleOptions,
  type ParamFreeKeyOf,
  type TranslationOf,
} from "@typedintl/core";
import { defineConfig } from "@typedintl/core/config";
```

| Export                                     | Kind                      | Purpose                                                             |
| ------------------------------------------ | ------------------------- | ------------------------------------------------------------------- |
| [`defineI18n`](#definei18noptions)         | function                  | The app's i18n object: instance, locales, `forLocale`, `ready()`.   |
| [`defineMessages(words, options?)`](#namespaces-definemessages-and-defaultwords) | function | The main language's file of a namespace: `export default defineMessages({ ... })`. Its import types `useTranslations(ns)`, `t.scope(ns)` and `loadNamespace(ns)`. `{ bundled: true }` makes a namespace whose words in every locale ship with the code that imports it. |
| [`defaultWords(namespace)`](#namespaces-definemessages-and-defaultwords) | function | A namespace's main-language words as plain data, synchronously, for code outside an instance. |
| [`glob`](#globmodules-options)             | function                  | Load catalogs from a bundler glob by `{locale}/{namespace}`.        |
| `catalogFromGlob(modules, { pattern, locale })` | function             | Merge one locale of an eager bundler glob into a catalog, so each locale can be its own chunk. |
| `lazyMessages<typeof en>()`                | function                  | `defineI18n`'s `messages` that types `t()` with the default catalog without bundling it; the default locale then loads through `load` (`i18n.preload(defaultLocale)` on servers), so every locale stays out of the entry chunk. |
| [`defineConfig`](#typedintlconfig)         | function                  | `typedintl.config.ts`, shared by the app and the CLI.               |
| [`createIntl`](#createintloptions)         | function                  | Create an `IntlInstance`.                                           |
| [`msg`](#msg)                              | function                  | A JSON-serializable message descriptor.                             |
| `messagesOf(t)`                            | function                  | A property-access view of a translator: `m.home.title()`, `m.status(404)`. Each message is typed once, so large catalogs type-check faster than with `t()` calls. |
| `trustedCatalog(catalog)`                  | function                  | Mark a catalog whose keys a build tool verified, so loading it skips the unsafe-key scan. Also exported alone from `@typedintl/core/trust`. See [Organizing translations](Organizing-Translations). |
| [`composeCatalogs`](#composecatalogs)      | function                  | Deep-merge catalog fragments with a precise merged type.            |
| [`variableList`](#variablelist)            | function                  | Let a translation have a different number of list entries.          |
| `simpleSyntax`                             | `SyntaxAdapter<"simple">` | The default syntax: `{name}` placeholders and `<tag>` rich text.    |
| [`escapingSyntax(syntax)`](#escapingsyntaxsyntax) | function           | Wraps a syntax so every string argument is escaped for HTML before it formats. |
| [`createMissingReporter(options?)`](#createmissingreporteroptions) | function | An `onMissing` that sends each distinct miss once per window, as a flat report of names. |
| `relayMisses`                              | function                  | An `onMissing` for the app's instance outside production: hands each miss to the watcher a test set with `watchMisses` from `@typedintl/core/testing` ([Testing](Testing)). |
| `serializeLocaleCookie(locale, options)`   | function                  | The `Set-Cookie` value that writes the locale cookie (`null` deletes it), on a server or as `document.cookie` in the browser. Options as [`SetLocaleCookieOptions`](Server-Reference#setlocalecookieoptions); `secure` is off unless set. |
| `localeCookie(locale, options)`            | function                  | The same cookie as a `LocaleCookie` (`name`, `value` and its attributes, `sameSite` lower-cased), for cookie APIs that set by name (Next.js `cookies().set()`, Hono's or Start's `setCookie`). `null` deletes it. Both throw a `TypeError` for a name, path, domain or `maxAge` not valid in a cookie, or `sameSite: "None"` without `secure: true`. |
| `TYPEDINTL_VERSION`                        | `string`                  | The installed library version.                                      |
| [Types](#types)                            | types                     | `LocaleShape`, `TranslationOf`, `Register`, `IntlInstance`, `IntlOf`, `TranslationFn`, ... |

`matchLocale(preferred, locales, defaultLocale, options?)` and `canonicalizeLocale(locale, options?)` are exported here too, the same functions as in `@typedintl/core/server`, so browser code can match a stored locale (`matchLocale([stored], locales, defaultLocale, { strict: true })`) without a server entry; they pull in no server code, and an app that does not import them ships none of it (about 1.3 KB gzip when it does). See [`matchLocale`](Server-Reference#matchlocalepreferred-locales-defaultlocale-options).

Test helpers (`createTestIntl`, `createMissRecorder`, the translation and hook mocks, `createErrorClientMock`) are in `@typedintl/core/testing`. See [Testing](Testing). `@typedintl/core/internal` is the runtime the CLI and the build plugins import: it is not public API and may change in any release, so do not import it.

`formatMessage(message, values, locale, options?)` from `@typedintl/core/syntax/icu` (and `/precompiled`) formats one ICU message in one locale outside any instance: text from `defaultWords()` or `bundledWords()` on an error page, in a Worker, a PDF or an email. The values are typed from the message, `options` takes `timeZone` and `escape: true` (escapes string values for HTML), tag renderers must return strings, and it never throws: a message it cannot format comes back as it is, with a warning in development. Under the build plugins, pass a catalog's text: they precompile only catalog messages.

## `defineI18n(options)`

Creates the app's i18n object from a config and either the default-locale catalog (`messages`) or the app's namespaces (`load: namespaces()`). Keys and params are typed from `messages` or from each namespace import, locales from the config, so no `Register` is needed. `@typedintl/core/providers/react` exports the same function with [bound hooks](React-Reference#definei18noptions).

```ts
import { defineI18n, type LocaleOf } from "@typedintl/core";
import { defineConfig } from "@typedintl/core/config";

const config = defineConfig({ locales: ["en", "de"] });
const en = { hello: "Hello" } as const;
const de = { hello: "Hallo" } as const;

export const i18n = defineI18n({ config, messages: en, load: { de } });
export type Locale = LocaleOf<typeof i18n>; // "en" | "de"
```

| Option                                               | Default                       | Purpose                                                                                                                                                                                                                  |
| ---------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `config`                                             | none                          | The object from `typedintl.config.ts`: `locales`, `defaultLocale`, `syntax`, `catalogs`, `lazy`, `errors`.                                                                                                                         |
| `locales`, `defaultLocale`                           | `["en", ...load keys]`, first | Inline alternatives when there is no `config`.                                                                                                                                                                           |
| `syntax`                                             | `"simple"`                    | A `SyntaxAdapter`: `icuSyntax` or `i18nextSyntax`. Only the simple syntax is built in. Required (with a matching id) when `config.syntax` is `"icu"` or `"i18next"`.           |
| `errors`                                             | none                          | `bindErrors(registry, options?)` from `@typedintl/core/errors`: checks `messages.errors` (or the section named by its `namespace`) against the registry, with the instance's syntax, and adds `errors` (below).                |
| `messages`                                           | none                          | The default-locale catalog (`as const`, or a module namespace), for an app that keeps its catalog in code. It types every `t()`. Leave it out with `load: namespaces()`, where each `useTranslations(ns)` is typed by the namespace it is given.                                                                                                                                    |
| `load`                                               | none                          | Other locales: `namespaces()` from `@typedintl/core/namespace` (namespaces imported from their catalog modules, [Namespaces](Split-Namespaces-Reference)), `glob(import.meta.glob(...))`, a map `{ de }` (eager) or `{ de: () => import(...) }` (lazy), or `(locale, namespace?) => catalog`. Eager map catalogs are checked against `LocaleShape<typeof messages>`. |
| `persist`                                            | `"localStorage"`              | Where `ready()` stores the locale in the browser: `"localStorage"`, `"cookie"`, `false`, or `{ storage, key = "locale", maxAge, domain, path = "/", secure = false, sameSite = "Lax", initial = true }`. The cookie attributes match the server's cookie; in development `sameSite: "None"` without `secure: true`, or a name, path or domain not valid in a cookie, throws a `TypeError`. `initial: false` stores only later changes, not the locale `ready()` starts in, so a visitor who never picks a language keeps following the browser's. |
| `onLoadError`                                        | `console.error` in dev        | `(error, { locale }) => void`, called when `ready()` cannot load the initial locale. The default locale stays active and `ready()` still resolves; the next `ready()` call retries.                                      |
| `fallbackLocale`, `onMissing`, `missing`, `strictParams`, `timeZone` | none, none, `"key"` (`"empty"` in production), `"warn"`, none     | As in [`createIntl`](#createintloptions).                                                                                                                                                                                |

The returned object:

| Member              | Description                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `intl`              | The `IntlInstance` (`t`, `setLocale`, `loadNamespace`, `subscribe`, ...).                                                                                                                                                                                                                                                                                                     |
| `locales`           | Supported locales, typed as the literal union.                                                                                                                                                                                                                                                                                                                                |
| `defaultLocale`     | The default locale: `config.defaultLocale`, else the first of `locales`, else `"en"`.                                                                                                                                                                                                                                                                                         |
| `isLocale(value)`   | Type guard for an exact supported locale.                                                                                                                                                                                                                                                                                                                                     |
| `forLocale(locale)` | An immutable instance fixed to `locale`, cached per locale, for servers and emails. Its `setLocale` rejects. It shares catalogs with `intl`, so a lazy locale renders the default until loaded (development warns): use `preload` for lazy locales. Throws for an unsupported locale. With `errors`, it has an `errors` client in that locale.                                |
| `preload(locale, options?)` | `await i18n.preload(locale)` loads the locale's catalog (a no-op when bundled or loaded) and resolves to `forLocale(locale)`. The Hono and TanStack Start presets do this per request. With `load: namespaces()`, `{ namespaces: [checkout] }` loads those namespaces too, each with its fallbacks ([Namespaces](Split-Namespaces-Reference#preloading-i18npreloadlocale--namespaces-)); development warns when it names none.                                                                                                                                                                                        |
| `ready()`           | SPA bootstrap: the stored locale, else the best match for `navigator.languages`, else the default; activates it, then persists every change (with `persist: { initial: false }`, only the later ones) and keeps `<html lang>` in sync. Resolves once active (immediately outside the browser). Idempotent. If the initial locale fails to load it reports through `onLoadError`, keeps the default and resolves; the next call retries. |
| `errors` | With the `errors` option: an [error client](Errors-Reference) bound to `intl` (`parse`, `message`, `present`, `toFormErrors`, ...). Pass the whole object to `createProblems(registry, { localize: i18n })` to localize problem responses on a server. |

A key of a `load` map that is not in `config.locales` is ignored, with a warning in development.

`defineI18n` only bundles the simple syntax (`{name}` placeholders and `<tag>` rich text), so the ICU parser never reaches a bundle that does not import it. Opt into ICU with `syntax: icuSyntax` from `@typedintl/core/syntax/icu`. The build plugins precompile the messages and leave the parser out. When the config names `syntax: "icu"` or `"i18next"` (what the CLI checks), leaving out the adapter is a compile error naming the import, and throws in development.

```ts nocheck
import { defineI18n } from "@typedintl/core";
import { bindErrors } from "@typedintl/core/errors";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { apiErrors } from "./contract/errors.ts";
import { errors } from "./locales/en/errors.ts";

export const i18n = defineI18n({
  locales: ["en", "de"],
  messages: { errors },
  syntax: icuSyntax,
  // a missing or mismatched message is a compile error here
  errors: bindErrors(apiErrors),
});
const problem = i18n.errors.from(
  await fetch("/api/cart").then((response) => response.json()),
);
i18n.forLocale("de").errors.message(problem); // the same problem in German
```

## `glob(modules, options?)`

Wraps an `import.meta.glob(...)` result (lazy or `{ eager: true }`) for the `load` option. Each path is split into `{locale}` and `{namespace}` by the config `catalogs` pattern (only the part from the `{locale}` segment on is matched, so the project-relative prefix does not matter), or by `{locale}/{namespace}.*` when the config has no pattern.

- Namespaces in `config.lazy` load on `intl.loadNamespace(name)`; every other namespace loads with its locale.
- `index` modules (barrels) are skipped.
- Default-locale modules that `messages` already holds (every namespace of the barrel) are skipped, so they are never imported twice. Exclude them from the glob too, `import.meta.glob(["./locales/*/*.ts", "!./locales/en/**"])`, or Vite reports the dynamic imports as ineffective. A default-locale namespace left out of the barrel (a lazy one) still loads from the glob; narrow the negation so it stays in.
- A module's catalog is its export named like the namespace (`export const checkout = {...}`), else its default export, else the module itself.
- Without a config, a path segment counts as a locale when it looks like a BCP 47 tag. The locale type is then `string`, so prefer a config.

`options.pattern` and `options.lazy` override the config.

## `typedintl.config`

`defineConfig(config)` from `@typedintl/core/config` returns `config` unchanged, keeping the literal locale types, and throws when `defaultLocale` is not one of `locales`. A field a config does not have (a misspelt `catalog` or `local`) is a type error. `syntax` defaults to `"simple"`; with `"icu"` or `"i18next"`, also pass the adapter to `defineI18n` (see above). `catalogs` names the catalog modules (TypeScript or JavaScript; the CLI's default is `locales/**/*.{ts,mts,js,mjs}`), as a pattern such as `"src/i18n/locales/{locale}/{namespace}.ts"`. Besides `locales`, `defaultLocale`, `syntax`, `catalogs` and `lazy`, it accepts `errors` (`{ registry, namespace = "errors" }`, a list of namespaces tried in order, or a list of `{ registry, namespace }` entries for several APIs; `defineI18n` requires `bindErrors(registry, { namespace })` to name the same, as a compile error and a development-time throw) and every [CLI option](CLI-Reference#configuration), `extends` and `requiredLocales` included (a config with `extends` may leave `locales` to its bases; `extendConfig(base, config)` combines two in code). Use erasable TypeScript only: the CLI imports it with Node's type stripping.

## `AssertLocales` and `LocaleParity`

`type _ = AssertLocales<typeof en, { de: typeof import("./locales/de") }>` compiles when every listed catalog matches `LocaleShape<typeof en>` (so in an i18next plural group only `_other` is required). Otherwise the error at that line shows, for each failing locale, its `missingKeys` and `unknownKeys`. `LocaleParity<TDefault, TOthers>` is the non-asserting form: `true` or that report.

## `createIntl(options)`

```typescript
function createIntl<TLocales, TDefaultLocale, TSyntax>(
  options: CreateIntlOptions<TLocales, TDefaultLocale, TSyntax>,
): IntlInstance<
  TLocales[TDefaultLocale],
  keyof TLocales & string,
  TSyntax["id"]
>;
```

The catalog of `defaultLocale` types `t()`. Every instance owns its state (locale, loaded catalogs, caches), so create one per request on a server and one per app in a browser.

| Option           | Type                                                | Default         | Description                                                                                                                                                                                                                                                                                                               |
| ---------------- | --------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `defaultLocale`  | key of `locales`                                    | required        | Initial active locale and the last step of the fallback chain. Its catalog types `t()`.                                                                                                                                                                                                                                   |
| `locales`        | `Record<string, object \| undefined>`               | required        | Every supported locale. Use `undefined` for a catalog that `load` fetches on demand. A locale missing from this map is rejected by `setLocale`.                                                                                                                                                                           |
| `locale`         | key of `locales`                                    | `defaultLocale` | Initial active locale when it should differ from `defaultLocale` (one instance per request locale). Missing keys still fall back to `defaultLocale`. Ignored if unknown.                                                                                                                                                  |
| `fallbackLocale` | key of `locales`                                    | none            | Locale tried after the active locale and its BCP 47 parents, before `defaultLocale`.                                                                                                                                                                                                                                      |
| `syntax`         | `SyntaxAdapter`                                     | `simpleSyntax`  | Message syntax: [`icuSyntax`](Syntax-Reference#typedintlcoresyntaxicu), [`i18nextSyntax`](Syntax-Reference#typedintlcoresyntaxi18next) or your own.                                                                                                                                                                               |
| `load`           | `(locale, namespace?) => object \| undefined \| Promise<object \| undefined>` | none            | Fetches locale catalogs and namespaces on demand. May return an ES module namespace (its `default` export is used). A namespace load that gives no object (an unknown namespace) is not kept, so a later call asks again.                                                                                                                                                                                                       |
| `onMissing`      | `(event: MissingTranslationEvent) => void`          | none            | Called for every fallback, miss and format error. An error it throws never reaches `t()`: each distinct error is logged once with `console.error` (up to 10 in all), and `t()` returns what it would have. [`createMissingReporter`](#createmissingreporteroptions) builds one that deduplicates and caps what it sends.                                                                                                                                                                                                                            |
| `missing`        | `"key" \| "empty" \| (event) => string`             | `"key"` outside production, `"empty"` in production | What `t()` and `t.match()` return when no locale can produce the message (the chain ends at `defaultLocale`, so the main language's text is used whenever it has the message). `t.list()` returns `[]` and `t.map()` returns `{}` regardless. A function that throws answers what the default would. See [Misses in production](#misses-in-production).                                                                                                                                                                                  |
| `strictParams`   | `"warn" \| "throw" \| false`                        | `"warn"`        | Outside production, checks each call's params against what its message needs (`ParamKind`) and flags values that render wrong: a missing param, `null` or `undefined`; anything but a number, bigint or numeric string for `plural`, `selectordinal` and `number`; anything but a valid `Date`, a number or a date string for `date` and `time`; an object or function where text goes. The value still renders as before; the call is reported to `onMissing` (`reason: "invalid-param"` with `param` and `expected`, or `"missing-params"`), then warned once per message (`"warn"`) or thrown as a `TypeError` (`"throw"`). `false` checks nothing. Production builds drop the check; the Vite plugin and `withTypedintl` run it in the dev-server browser too. `createTestIntl` defaults to `"throw"`. |
| `timeZone`       | `string`                                            | none            | IANA time zone (`"UTC"`, `"Europe/Paris"`) of dates formatted in messages, passed to the syntax adapter (ICU `date`, `time` and skeletons, i18next `datetime`). Wins over the adapter's own `timeZone`; a named ICU style with its own `timeZone` keeps it. Set it on servers so server and browser render the same text. |

**Fallback chain** for a lookup: the active locale, its BCP 47 parents that exist in `locales` (`fr-CA` then `fr`), then `fallbackLocale`, then `defaultLocale`. With `load`, `setLocale`, `preloadLocale` and `loadNamespace` load every lazy catalog of that chain, not only the requested locale, so a key missing from `fr-CA` falls back to `fr` as soon as the switch resolves.

**`MissingTranslationEvent`**

| Field            | Type                                              | Meaning                                                                                                                |
| ---------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `locale`         | `string`                                          | Active locale when the lookup happened.                                                                                |
| `key`            | `string`                                          | Full dotted key, including any `t.scope()` prefix.                                                                     |
| `fallbackLocale` | `string \| undefined`                             | The locale that supplied the message instead (a fallback hit).                                                         |
| `reason`         | `"format-error" \| "missing-params" \| "not-loaded" \| "invalid-param" \| undefined` | `"format-error"`: the syntax adapter threw. `"missing-params"`: `@typedintl/core/errors` could not supply a message's params, or a message rendered without an argument it uses (`param`; outside production, from every syntax). `"not-loaded"`: the key's namespace had not loaded yet and its load started ([Namespaces](Split-Namespaces-Reference#render-time-loads)). `"invalid-param"` (outside production only, see `strictParams`): the call passed an argument of the wrong kind. Absent for plain misses and fallbacks. An exhaustive `switch` over it handles all four. |
| `param`          | `string \| undefined`                             | The argument that was not passed (`"missing-params"`) or had the wrong kind (`"invalid-param"`).                       |
| `expected`       | `ParamKind \| undefined`                          | What `param` needed (only with `reason: "invalid-param"`): `"text"`, `"value"`, `"select"`, `"number"`, `"date"` or `"tag"`. |
| `namespace`      | `string \| undefined`                             | The namespace that had not loaded (only with `reason: "not-loaded"`).                                                  |
| `error`          | `unknown`                                         | The error the adapter threw (with `reason: "format-error"`).                                                           |

```ts
import { createIntl, type LocaleShape } from "@typedintl/core";

const en = { greeting: "Hello {name}", nav: { home: "Home" } } as const;
const fr: LocaleShape<typeof en> = {
  greeting: "Bonjour {name}",
  nav: { home: "Accueil" },
};

const intl = createIntl({
  defaultLocale: "en",
  fallbackLocale: "en",
  locales: { en, fr },
  onMissing: ({ locale, key }) => console.warn(`missing ${key} in ${locale}`),
});

intl.t("greeting", { name: "Ada" }); // "Hello Ada"
```

### Misses in production

With no `missing` set, a message no locale of the chain has renders `""` in production and its key elsewhere; `onMissing` hears every miss either way. Production is `process.env.NODE_ENV === "production"`, read as written so bundlers replace it. Where there is no `process` and nothing replaced it (an unbundled browser script), or reading it throws (Deno without `--allow-env`), the default counts as production too, the same rule form errors follow, so a browser bundle and the server it hydrates from agree. Set `NODE_ENV=production` on the server or have the bundler replace it (watch unbundled Cloudflare Workers with `nodejs_compat`, and Bun): the server's `NODE_ENV` must match the client build's, or hydration fails on a miss.

## `createMissingReporter(options?)`

An `onMissing` handler that sends each distinct miss (same reason, key, locale, argument and namespace) once per window, as a flat `MissingReport`: `reason` (`"missing"`, `"fallback"` or the event's reason), `key`, `locale`, and the `fallbackLocale`, `namespace`, `param` or error name when the event has one. It never sends argument values or error messages, cuts each string to 200 characters (keys are otherwise sent as `t()` got them, so don't build keys from personal data), never throws, and remembers at most `max` reports. When the cap drops misses, one `DroppedMissingReports` (`{ reason: "dropped", count }`) follows with the first miss of a later window. Windows run on a monotonic clock.

| Option     | Default              | Meaning                                                                                  |
| ---------- | -------------------- | ---------------------------------------------------------------------------------------- |
| `sink`     | `console.warn`       | `(report) => void`: a logger, a tracing span, a metrics counter. An error it throws is swallowed. |
| `dedupeMs` | `3_600_000` (1 hour) | Length of a window, at least one second.                                                 |
| `max`      | `50`                 | Most misses sent per window; the rest are counted into the `"dropped"` report.           |

```ts
import { createIntl, createMissingReporter } from "@typedintl/core";

const en = { title: "Shop" } as const;
const intl = createIntl({
  defaultLocale: "en",
  locales: { en },
  onMissing: createMissingReporter({ sink: (report) => console.info("i18n miss", report) }),
});
```

## `escapingSyntax(syntax)`

Wraps any syntax (`simpleSyntax`, `icuSyntax`, `i18nextSyntax`, your own) so that every string argument is escaped for HTML (`&`, `<`, `>`, `"`, `'`) before it formats. Use it as the `syntax` of an instance whose messages become HTML strings, such as emails and PDFs. The syntax keeps its id and param types, and an app that does not import it ships none of its code. Leave it out where the output is text or React nodes, which escape on their own.

```ts
import { createIntl, escapingSyntax } from "@typedintl/core";
import { icuSyntax } from "@typedintl/core/syntax/icu";

const en = { hello: "Hello {name}, your order has shipped." } as const;
const email = createIntl({
  defaultLocale: "en",
  locales: { en },
  syntax: escapingSyntax(icuSyntax),
});
const html = `<p>${email.t("hello", { name: "<Ada>" })}</p>`;
// "<p>Hello &lt;Ada&gt;, your order has shipped.</p>"
```

## Namespaces: `defineMessages` and `defaultWords`

A namespace is a catalog module: the main language's file exports `defineMessages({ ... })`, every other language's file exports plain words checked with `satisfies TranslationOf<typeof ns>`, and code imports it by a name with no language (`#locales/checkout`). The import is a handle, not the words: pass it to `useTranslations(ns)`, `t.scope(ns)`, `intl.loadNamespace(ns)` or `i18n.preload(locale, { namespaces: [ns] })`, and use `load: namespaces()` from `@typedintl/core/namespace` in `defineI18n`. See [Namespaces](Split-Namespaces-Reference).

- `defineMessages(words, { bundled: true })` returns a `BundledNamespace`: its words in every locale are part of the code that imports it, so it never waits for a load. Read them with `bundledWords(ns)` from `@typedintl/core/namespace`. Keep it for small sets of words that must render when nothing can load (a fatal error page).
- `defaultWords(ns)` returns a namespace's main-language words as plain, deeply frozen data, synchronously, for code outside the runtime (an error document, a 404, an email, a build script). Under the build plugins a handle carries only loaders, so load the words first (`await i18n.preload(i18n.defaultLocale, { namespaces: [ns] })`); it throws when they are not in memory.
- `ParamFreeKeyOf<typeof ns>` is the keys whose message takes no params, for a prop that names a message; `ParamFreeKeyOf<typeof ns, "summary">` gives the keys under `summary`, relative to it.

```ts
// src/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({ title: "Checkout", summary: { total: "Total" } });

// src/locales/de/checkout.ts
import type { TranslationOf } from "@typedintl/core";
import type checkout from "#locales/checkout";

export default {
  title: "Kasse",
  summary: { total: "Summe" },
} satisfies TranslationOf<typeof checkout>;

// labels.ts
import { defaultWords, type ParamFreeKeyOf } from "@typedintl/core";
import checkout from "#locales/checkout";

export type SummaryKey = ParamFreeKeyOf<typeof checkout, "summary">; // "total"
export const englishTitle = (): string => defaultWords(checkout).title;
```

## `IntlInstance`

What `createIntl` returns. All members are bound arrow functions or properties, so they can be passed around detached.

| Member                              | Signature                                                | Description                                                                                                                                                                                                                                                                                                            |
| ----------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `t`                                 | [`TranslationFn`](#the-t-function)                       | The typed translation function for the active locale.                                                                                                                                                                                                                                                                  |
| `getLocale()`                       | `() => TLocale`                                          | The active locale.                                                                                                                                                                                                                                                                                                     |
| `setLocale(locale)`                 | `(locale: TLocale) => Promise<void>`                     | Switch the active locale, loading its catalog first when needed. A newer call wins over a slower older one. Rejects with `[typedintl] Unknown locale "x"` for a locale that is not in `locales` (or has no catalog and no `load`); the active locale is unchanged. Rejects with the loader's error when loading fails. |
| `preloadLocale(locale)`             | `(locale: TLocale) => Promise<void>`                     | Load a catalog (and the rest of its fallback chain) without activating it. Concurrent calls share one request; a failed load is retried by a later call.                                                                                                                                                               |
| `loadNamespace(namespace, locale?)` | `(namespace: string \| Namespace, locale?: TLocale) => Promise<void \| TranslationFn>` | Load a namespace (dotted path such as `"checkout.cart"`) and merge it into the catalog, for `locale` and every locale of its fallback chain. `locale` defaults to the active locale. Given a namespace import (`loadNamespace(checkout)`), it resolves to `t` over its words once loaded.                                                                                                                                   |
| `has(key, locale?)`                 | `(key: string, locale?: string) => boolean`              | `true` when some locale in the chain has a string at `key` (with the i18next syntax, also a plural base key such as `item` for `item_one` / `item_other`). Does not format and does not call `onMissing`.                                                                                                              |
| `getSnapshot()`                     | `() => number`                                           | Version counter for `useSyncExternalStore`: increases whenever anything visible to `t()` changes.                                                                                                                                                                                                                      |
| `subscribe(listener)`               | `(listener: (locale: TLocale) => void) => () => void`    | Listen for changes; returns an unsubscribe function. Stable identity, so `useSyncExternalStore(intl.subscribe, intl.getSnapshot)` works.                                                                                                                                                                               |

An `IntlInstance` or `TranslationFn` over a wider catalog is assignable to one over a narrower catalog (`TranslationFn` is covariant in its catalog), also through a generic receiver. The reverse is refused. See [Type safety](Type-Safety#catalogs-that-mount-other-catalogs).

## The `t` function

`t` is a typed, never-throwing function. Params are exact: a missing, extra or wrongly typed param is a compile error.

| Call                                       | Result                                                                                                           |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `t("a.b", params?)`                        | The message at the dotted key, formatted with the syntax.                                                        |
| `t(($) => $.a.b, params?)`                 | Same, chosen with a selector (good for refactoring and autocomplete). Selectors must be pure; the key is cached. |
| `t(msg("a.b", params?))`                   | Same, from a serializable [descriptor](#msg).                                                                    |
| `t.list(key \| selector, params?)`         | Format every string of an array message (always an array, never a tuple); `[]` when missing.                     |
| `t.map(key \| selector, params?)`          | Format every message of a flat object (`{}` when missing).                                                       |
| `t.map(key \| selector, (item, i) => R)`   | Map an array of message objects; `item` has one formatter per field. Returns `readonly R[]`. A field named `then` is left out of the item and its type, so an item is never a thenable (an `async` callback can return it): read such a field with `t("steps.0.then")`. |
| `t.match(key \| selector, value, params?)` | Translate the entry of a flat object selected by `value`, such as an HTTP status.                                |
| `t.scope(namespace)`                       | A `t` whose keys are relative to `namespace` (a catalog object path).                                            |
| `t.scope(ns, subtree?)`                    | A `t` over a [namespace](#namespaces-definemessages-and-defaultwords)'s words (optionally below `subtree`). Synchronous: before the namespace loads, its keys report `not-loaded` and start the load. |
| `t.has(key)`                               | Whether a string message exists at `key`, relative to the translator's namespace, in the active locale or its fallback chain. Does not format and does not call `onMissing`. A `true` answer narrows a runtime `key` to the translator's keys, so `t(key)` needs no cast. |

`t()` keeps the locale and message it found for each key (up to 8,192 keys per scope) until the locale changes or a load changes a catalog, so a repeated call skips the lookup. A catalog object changed in place after it was handed to `createIntl` is therefore not read live: a key added, changed or deleted in place stays as `t()` first saw it, and `t.has()` can disagree with `t()`. Give a changed catalog to a load (`loadNamespace`, a `load` function) instead of changing the object.

When the message has tags (`<b>...</b>`), each tag name is a required renderer param. If every renderer returns a string the result is a string; otherwise it is a list of parts (and a `ReactNode` through the React providers). See [Message syntax](Message-Syntax#rich-text).

```ts
import { createIntl } from "@typedintl/core";

const en = {
  greeting: "Hello {name}",
  nav: { home: "Home", items: ["One", "Two"] },
  status: { 200: "OK", 404: "Not found" },
  people: [{ name: "Ada", role: "Engineer" }],
} as const;

const intl = createIntl({ defaultLocale: "en", locales: { en } });
const { t } = intl;

t("greeting", { name: "Ada" }); // "Hello Ada"
t(($) => $.nav.home); // "Home"
t.list("nav.items"); // ["One", "Two"]
t.map("status"); // { 200: "OK", 404: "Not found" }
t.match("status", 404); // "Not found"
t.map("people", (person) => `${person.name()} (${person.role()})`); // ["Ada (Engineer)"]
t.scope("nav")("home"); // "Home"
intl.has("nav.home"); // true
```

## `msg`

```typescript
function msg<TKey extends string>(
  key: TKey,
): MessageDescriptor<TKey, undefined>;
function msg<
  TKey extends string,
  const TParams extends Record<string, unknown>,
>(key: TKey, params: TParams): MessageDescriptor<TKey, TParams>;
function msg<TCatalog extends object, TSyntaxId extends string = "simple">(
  ...args: [selector, ...params]
): MessageDescriptor<LeafPaths<TCatalog>, never>;
```

Create `{ $typedintl: 1, key, params? }`: a plain object you can store, send over the wire or put in a route's `loader` result, and translate later with `t(descriptor)`. Params are checked when the descriptor is passed to `t()`. The selector form checks them immediately against an explicit catalog type (pass the syntax id for non-simple syntaxes: `msg<typeof en, "icu">(...)`).

```ts
import { createIntl, msg } from "@typedintl/core";

const en = { welcome: "Welcome, {name}", title: "Home" } as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

const descriptor = msg("welcome", { name: "Ada" });
intl.t(descriptor); // "Welcome, Ada"
intl.t(msg<typeof en>(($) => $.title)); // "Home"
```

## `composeCatalogs`

```typescript
function composeCatalogs<const TCatalogs extends readonly object[]>(
  ...catalogs: TCatalogs
): MergeAll<TCatalogs>;
```

Deep-merge catalogs left to right: later wins, arrays are replaced, inputs are not mutated and the unsafe keys `__proto__`, `constructor` and `prototype` are dropped. The result keeps a precise merged type, so feature modules can each own a slice of the catalog.

```ts
import { composeCatalogs, createIntl } from "@typedintl/core";

const common = { app: { name: "Shop" } } as const;
const checkout = { checkout: { title: "Checkout" } } as const;

const en = composeCatalogs(common, checkout);
const intl = createIntl({ defaultLocale: "en", locales: { en } });
intl.t("checkout.title"); // "Checkout"
```

## `variableList`

```typescript
const variableList: (items: readonly string[]) => VariableList;
```

`LocaleShape` requires arrays to have the same length as the default locale's. Wrap an array that may differ per language (a list of steps, say) in `variableList(...)` in the default catalog to relax that rule.

## Types

| Type                                                                                                                                                                                 | Description                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `LocaleShape<T>`                                                                                                                                                                     | The shape a translation must have to match the default catalog `T`: same keys, any strings, same tuple lengths (except `VariableList`s). In an i18next plural group (`item_one`, `item_other`) only `_other` is required. |
| `Register`                                                                                                                                                                           | Open interface you augment with `{ intl: typeof intl }` to type the unbound React hooks, `T`, Next's `getTranslations`, `createErrorResolver` and `tiError`. Two optional members: `maxDepth` (a number, default `8`) raises how many levels of nesting key, scope and selector types expand, for catalogs keyed by deep folder paths (set it no higher than the deepest key needs: a deeper limit costs type-checking time); `syntax` (such as `"icu"`) names the message syntax when no single instance is registered, as in a monorepo of several apps, so `formErrors<Catalog>()` and `useTranslations<Catalog>` type ICU params without a syntax argument. See [Type safety](Type-Safety). |
| `TranslationOf<typeof ns>`                                                                                                                                                           | The shape another language's file of a namespace must have: `export default { ... } satisfies TranslationOf<typeof checkout>`. The namespace form of `LocaleShape`.                                                       |
| `Namespace<TWords>`, `BundledNamespace<TWords>`, `WordsOf<typeof ns>`, `NamespacesSource`                                                                                            | A namespace import (`defineMessages` result), one whose words ship in every locale (`{ bundled: true }`), its main-language words, and what `namespaces()` returns.                                                     |
| `ParamFreeKeyOf<TSource, TSection?>`                                                                                                                                                 | Keys of a namespace (or catalog) whose message takes no params, optionally under one section and relative to it.                                                                                                         |
| `ParamKind`, `StrictParams`                                                                                                                                                          | What a message argument needs at run time (`"text"`, `"value"`, `"select"`, `"number"`, `"date"`, `"tag"`), and the `strictParams` values.                                                                              |
| `MissingReport`, `DroppedMissingReports`, `MissingReporterOptions`                                                                                                                   | The reports and options of [`createMissingReporter`](#createmissingreporteroptions).                                                                                                                                      |
| `LocaleCookie`, `SetLocaleCookieOptions`                                                                                                                                             | What `localeCookie` returns, and the cookie options of `serializeLocaleCookie` and `localeCookie`.                                                                                                                         |
| `RegisteredCatalog`, `RegisteredLocale`, `RegisteredSyntax`                                                                                                                          | Catalog, locale union and syntax id of the registered instance (fallbacks when nothing is registered).                                                                                                                    |
| `IntlInstance<TCatalog, TLocale, TSyntaxId>`                                                                                                                                         | What `createIntl` returns.                                                                                                                                                                                                |
| `IntlOf<TCatalog, TLocale = RegisteredLocale, TSyntaxId = RegisteredSyntax>`                                                                                                         | An instance over the catalog `TCatalog`, with the registered locale and syntax by default: the type shared code takes. See [Type safety](Type-Safety#catalogs-that-mount-other-catalogs).                               |
| `TranslationFn<TCatalog, TSyntaxId, TRich>`                                                                                                                                          | The type of `t`. `TRich` replaces the rich-text part list in the return type (React uses `ReactNode`).                                                                                                                    |
| `CreateIntlOptions`                                                                                                                                                                  | Option types.                                                                                                                                                                                                             |
| `KeyPaths`, `LeafPaths`, `ListPaths`, `MapPaths`, `ArrayMapPaths`, `ScopePaths`, `LookupPath`                                                                                        | Dotted-path unions of a catalog (string keys, arrays, flat maps, arrays of objects, scopes) and the value at a path. Nesting deeper than 8 levels (or `Register["maxDepth"]`) is not typed.                                                           |
| `KeyParams<TCatalog, TSyntaxId, TPath>`                                                                                                                                              | The params object of the message at `TPath`.                                                                                                                                                                              |
| `ParamsArgs`, `ExactParamsArgs`, `UnknownParam`                                                                                                                                      | Rest-argument tuples for params, and the marker type shown for an unknown param key.                                                                                                                                      |
| `SyntaxAdapter`, `FormatContext`, `SyntaxId`, `SyntaxParamMap`, `SyntaxKeyMap`, `InferSyntaxParams`, `ParseSimpleParams`                                                             | The extension points for [custom syntaxes](Message-Syntax#writing-your-own-syntax). `SyntaxAdapter.paramKinds(template)`, optional and for development only, returns each argument's `ParamKind`, so `strictParams` checks the syntax's calls; add it in a statement production builds drop. |
| `MessageDescriptor`, `MessagePart`, `RichResult`, `TagChildren`, `TagRenderers`, `LocalizedString`, `MappedObjectItem`, `SelectorNode`, `SelectorLeaf`, `SelectorBranch`             | Types behind `msg`, rich text and selectors.                                                                                                                                                                              |
| `Messages`, `MessageFn`, `MatchFn`                                                                                                                                                   | What `messagesOf(t)` returns, and its message and `status(404)` members.                                                                                                                                                  |
| `MissingBehavior`, `MissingTranslationEvent`, `CatalogLoader`, `CatalogObject`, `CatalogValue`, `VariableList`                                                                       | Option and catalog types.                                                                                                                                                                                                 |
| `I18n`, `I18nBase`, `DefineI18nOptions`, `I18nConfig`, `ErrorsConfig`, `ErrorsConfigEntry`, `CatalogSource`, `GlobSource`, `GlobOptions`, `CatalogPattern`, `CatalogPatternEntry`, `LazyCatalog`, `PersistOption`, `PersistOptions`, `PreloadOptions`, `SyntaxName`, `LoadKeys`, `ErrorBindingLike` | Types of `defineI18n`, its options, config and sources.                                                                                                                                                                           |
| `AssertLocales`, `LocaleParity`                                                                                                                                                      | See [above](#assertlocales-and-localeparity).                                                                                                                                                                             |
| `LocaleOf<T>`, `DefaultLocaleOf<T>`                                                                                                                                                  | Locale union and default locale of a config or `defineI18n()` result.                                                                                                                                                     |
