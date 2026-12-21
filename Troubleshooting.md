## Type errors

The catalog of common type errors (a misspelled key, a missing or extra parameter, a wrong parameter type, a missing locale key, rich-text renderers, `msg` with ICU) and how to read them lives in [Type safety](Type-Safety#reading-type-errors). The sections below cover the limits and runtime problems.

## Nesting deeper than 8 levels is not typed

Key, selector and scope types expand at most 8 levels of nested objects. Past that, the key union contains a marker instead of silently losing keys:

```ts
import { createIntl } from "@typedintl/core";

const en = {
  a: { b: { c: { d: { e: { f: { g: { h: { i: "deep" } } } } } } } },
} as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

// @ts-expect-error depth 9 is not typed
intl.t("a.b.c.d.e.f.g.h.i");
```

```text
Argument of type '"a.b.c.d.e.f.g.h.i"' is not assignable to parameter of type '"a.b.c.d.e.f.g.[typedintl] nesting deeper than 8 levels is not typed"'.
```

A string at the eighth segment is fine; an object at the eighth segment is where typing stops. Flatten the catalog (`"a.b.c.d.e.f.g.h.i"` is a valid flat key at any depth if you keep it as a single property name) or restructure so that the nesting is shallower, or raise the limit with `maxDepth` in [`Register`](Core-Reference#types). Deep nesting is also a smell: namespaces by feature (`checkout.cart.title`) rarely need more than 3 or 4 levels.

## Message too complex

The type-level ICU parser is bounded so that checking a catalog stays fast. A message that exceeds a limit gets a required parameter named `"[typedintl] message too complex"`, so calls fail to compile instead of accepting anything:

| Limit                                              | Reason in the error                                      |
| -------------------------------------------------- | -------------------------------------------------------- |
| More than 40 cases in one `plural` / `select`      | `more than 40 select cases`, `more than 40 plural cases` |
| More than 80 arguments and branches in one message | `more than 80 arguments and branches`                    |
| More than 128 nested braces in one argument        | `argument block nests more than 128 braces`              |

```text
Object literal may only specify known properties, and 'n' does not exist in type 'Exact<Prettify<{ readonly "[typedintl] message too complex": "more than 40 select cases"; }>, ...>'.
```

The runtime has no such limits (the parser itself allows nesting to 32 levels), only the types do. Fixes, in order of preference:

1. Split the message. A `select` with dozens of cases is usually a lookup table: store one message per case in an object and use `t.match("status", value)`, which types each entry on its own.
2. Move the big select out of the message and choose the variant in code.
3. As a last resort, keep that message in a separate catalog that you call through an untyped wrapper.

## ICU: unsupported argument types

ICU's `spellout`, `duration` and `ordinal` argument types (and anything else that is not `number`, `date`, `time`, `plural`, `selectordinal` or `select`) are not supported by the runtime. They are also reported when you call the message:

```ts
import { createIntl } from "@typedintl/core";
import { icuSyntax } from "@typedintl/core/syntax/icu";

const en = { spelled: "{n, spellout}" } as const;
const intl = createIntl({
  defaultLocale: "en",
  locales: { en },
  syntax: icuSyntax,
});

// @ts-expect-error unsupported ICU argument type
intl.t("spelled", { n: 1 });
```

```text
Object literal may only specify known properties, and 'n' does not exist in type 'Exact<Prettify<{ readonly "[typedintl] unsupported ICU argument type": "spellout"; }>, ...>'.
```

For spelled-out numbers, format in code (for example with `Intl.NumberFormat` and a locale-specific library) and pass the result as a string argument. At runtime such a template throws `ICUSyntaxError`, which `createIntl` reports as a `format-error` to `onMissing` before it tries the next locale.

## ICU: `select` or `plural` without `other`

ICU requires an `other` case in every `select`, `plural` and `selectordinal`. Without one the message fails to type-check, through a required ``[typedintl] select/plural needs an `other` case`` key that names the argument:

```ts
import { createIntl } from "@typedintl/core";
import { icuSyntax } from "@typedintl/core/syntax/icu";

const en = { pronoun: "{who, select, male {He} female {She}}" } as const;
const intl = createIntl({
  defaultLocale: "en",
  locales: { en },
  syntax: icuSyntax,
});

// @ts-expect-error add an `other {They}` case
intl.t("pronoun", { who: "male" });
```

At runtime such a template fails to parse (`MISSING_OTHER_CLAUSE`), and `createIntl` reports a `format-error` and tries the next locale.

## Other ICU runtime errors

Other ICU errors you may meet at runtime, all reported the same way and found earlier by `typedintl check` (`icu-syntax` rule): an unbalanced or stray `}` (always an error), and an apostrophe that quotes more than you intended (`'{'` is a literal brace; write `''` for a literal apostrophe).

## Type-checking is slow

typedintl does its work in the type system, so very large catalogs cost compile time. If `tsc` or your editor slows down after adding catalogs:

1. **Measure first.** `tsc --noEmit --extendedDiagnostics` shows total check time and instantiations; `tsc --generateTrace trace` and the trace viewer show which expression is expensive.
2. **Scope `t`.** A namespace's translator (`useTranslations(checkout)`, `getTranslations(checkout)`) and `t.scope("checkout")` check keys against one namespace or subtree instead of the whole catalog union.
3. **Keep catalogs shallow and messages simple.** The number of leaf paths and the length of ICU messages drive the cost. Split giant `plural` and `select` messages as described above.
4. **Split catalogs into namespaces by feature** (one module per namespace, imported where it is used), or combine in-code catalogs with `composeCatalogs`. This keeps files manageable; if one default catalog is truly huge, scoping (step 2) is what keeps individual call sites cheap.
5. **Use a current TypeScript.** The library needs TypeScript 5.4 or newer (CI type-checks it with 5.4 and 7.0); newer compilers are generally faster at large unions.
6. **Avoid `msg(selector)` with very large catalogs.** Its type is a union over every leaf path. Prefer `msg("key", params)` there; the descriptor is still checked when you call `t(descriptor)`.

If a single call reports "Type instantiation is excessively deep and possibly infinite", scope that call (step 2) or simplify the message it targets.

## Runtime messages

| Message                                                                         | Cause and fix                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[typedintl] Unknown locale "xx"`                                               | `setLocale` called with a locale that is not in `locales` (or has no catalog and no `load`).                                                                                                                                        |
| `[typedintl] Missing <IntlProvider>`                                            | A React hook ran outside a provider. Wrap the tree, and in Next.js use the client wrapper from [Next.js](Integrating-with-Next.js).                                                                                                 |
| `setRequestLocale() called outside a React Server Component request scope`      | You called it in a route handler, Server Action or script. Use `runWithLocale(locale, fn)` from `@typedintl/core/server`.                                                                                                                 |
| `setRequestLocale("x") conflicts with the enclosing runWithLocale("y") scope`   | Two different locales for one request. Pass the right one to `runWithLocale`.                                                                                                                                                       |
| `useTranslations is a client API; use it in a "use client" component`           | A client-only export (`useTranslations`, `useLocale`, `IntlProvider`, `T`, ...) ran in the React Server Components graph. Use `await getTranslations()` / `await getLocale()` there, or move the code into a `"use client"` module. |
| `getPathname(): refusing "javascript:..."`                                      | `getPathname` only passes through http(s), mailto and tel URLs. Other schemes throw (in any letter case) instead of producing a URL for `redirect()`.                                                                               |
| `Route param "slug" must not contain "." or ".." path segments`                 | An explicit route param would have escaped its segment (`/docs/../admin`). Validate or slugify user input before building the URL.                                                                                                  |
| `getTranslations(): unsupported locale "x"` (`RangeError`, client and server)   | The explicit `locale` is not in `locales`. Both builds reject it; omit it (or pass `""`) to use the active locale.                                                                                                                  |
| `Missing route param "id" for pattern "/users/[id]"`                            | A localized route with a dynamic segment was built without a value. Pass `params`, or a concrete path.                                                                                                                              |
| `Maximum ICU nesting depth (32) exceeded`, `Unexpected '}'`                     | Malformed ICU message; fix the catalog string.                                                                                                                                                                                      |
| A key is returned instead of text (empty text in production)                    | The key is missing from the whole fallback chain. With no `missing` set, a miss renders the key in development and `""` in production (`NODE_ENV=production`, or no `process` and nothing replaced `process.env.NODE_ENV`). Check `onMissing`, or run `typedintl check`. The server's `NODE_ENV` must match the client build's, or hydration fails on a miss. |
| `[typedintl] t("cart.items") in "en": param "count" needs a number (or a numeric string), got …` | Outside production, a param TypeScript could not vouch for (from an API or storage) renders wrong: missing, `null`, a non-number for `plural`, `selectordinal` or `number`, an invalid date, an object where text goes. It warns once per message and reports `invalid-param` (or `missing-params`) to `onMissing`; `createTestIntl` throws it as a `TypeError`. Fix the value at its source. `strictParams: false` turns the check off; production builds drop it. |
| An `onMissing` handler's error in `console.error`                               | `t()` never throws because of `onMissing` or a `missing` function: each distinct error is logged once (up to 10 in all) and `t()` returns what it would have. Fix the handler; to fail a test on a miss, use a recorder's `verify()` (see [Testing](Testing#failing-a-test-on-a-miss)). |
| `[typedintl] The locale cookie "locale" has SameSite=None without Secure, which browsers reject: set secure: true` (`TypeError`) | The locale cookie is checked when `createLocaleMiddleware`, `i18nMiddleware` or `createProxy` is created (and by `serializeLocaleCookie` and, in development, `persist`). Set `secure: true` with `sameSite: "None"`. `[typedintl] Invalid locale cookie: {...}` means a `sameSite` other than `Lax`, `Strict` or `None` (case-sensitive), or a name, path, domain or `maxAge` not valid in a cookie. |
| `[typedintl] useTranslations(promise) needs React 19`                           | `useTranslations(promise)` suspends with React 19's `use`, which React 18 lacks. Await the promise in a loader or effect and call `useTranslations()` without it, or upgrade React.                                                 |
| Client Components render the default locale on the server in Next.js            | A lazily loaded locale is not in the client bundle during SSR. Pass `messages={await getMessages()}` to the `IntlProvider` in the `[locale]` layout. See [Next.js](Integrating-with-Next.js).                                       |
| A TanStack Start server function runs in the default locale                     | Server functions do not see the page URL. Add `localeFunctionMiddleware(i18n)` to them; it sends the client's locale in the `x-typedintl-locale` header. See [TanStack Start](Integrating-with-TanStack-Start).                     |
| Dates differ between the server render and the browser (hydration warning)      | The server and the browser format in different time zones. Pass one `timeZone` to `createIntl` / `defineI18n` (or `createICUSyntax`), or `<IntlProvider timeZone>` in React.                                                        |

## Error contract

**`registry-load-failed` from `onIssue`.** An error client given a loader (`createErrorClient(() => import("./api-errors"), { intl })`) could not use the module. The loader must resolve to a registry made by `defineErrors`, not a clone, a JSON round trip or a spread copy; the module's `default` export is used when it is a registry, else its one registry export, and a module with several, or none, fails the load (the issue names its exports). A registry that fails the development-time validation fails the load with the same message `defineErrors` used to throw. The next `parse()`, `throwIfProblem()` or `preload()` tries again; synchronous calls and renders do not.

**`errorMessages({ part: true })({ ... })` is a type error.** Without the registry type argument it would check nothing. Write `errorMessages<typeof apiErrors, "icu", true>({ part: true })({ ... })`, or pass the registry value as the first argument.

**A build fails with "the chunk … is imported by a chunk it imports".** The Vite plugin found a static import cycle between its chunks that would crash the app at startup. Turn typedintl's chunk groups off with `output.codeSplitting: false` (Vite 8) or an object `output.manualChunks` (Vite 6 and 7), and report it.

**`errors.validation.greater_than.message is missing (code validation.greater_than)` from `errorMessages`.** The `validationCodes` preset includes `validation.greater_than`, `validation.less_than`, `validation.min_date` and `validation.max_date` (exclusive number bounds and date bounds from Zod and Valibot). Add a message for each to every locale's errors catalog; `min_date` and `max_date` receive the bound as a formatted date string (`{min}`, `{max}`).

**`problems.validation` is not callable (typed `never`).** It maps schema issues onto the preset's codes, so it exists only when the registry `extends` `validationCodes`. Add the preset, or build field errors with `problems.field(...)`.

## CLI

| Message                                                                                | Cause and fix                                                                                                                                                                   |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Invalid config …: unknown key "x"; valid keys: …` (exit 2)                            | A JSON config has a key the CLI does not know, often a typo (the message suggests the closest key). Keys of `rules` must be rule IDs: `unknown rule "x"; valid rules: …`.       |
| `Pass --out <dir> to write migrated catalogs to a directory, or --in-place …` (exit 2) | `migrate` writes only where asked: pass `--out <dir>`, `--in-place` (with `--to icu` it overwrites the inputs), or `--dry-run` to preview.                                      |
| `invalid-catalog` on a `.json` file, or `… is a JSON catalog …` failing the build | Catalogs are TypeScript or JavaScript modules. Convert JSON catalogs with `typedintl migrate --to namespaces` (a `{namespace}` catalogs pattern) or `typedintl migrate --from json --in <dir> --in-place`, set the `catalogs` pattern and `"#locales/*"` import it prints, and delete the JSON files once `typedintl check` passes. See [`typedintl migrate`](CLI-Reference#typedintl-migrate). |
| `undefined-typed-key` | A key built from variables can be one the catalog lacks: the variable's TypeScript type allows it. Add the key, narrow the type, or, for a key the app adds another way, write `// typedintl-ignore-next-line -- reason` above the call. See [Keys built from variables](CLI-Reference#keys-built-from-variables). |
| `key-types-unread` | The TypeScript types could not be read (a named `tsconfig` that does not exist, `typescript` not installed, a compiler that fails), so keys built from variables were resolved by their syntax alone. Install `typescript`, fix `tsconfig`, or set `"keyTypes": false`. |
| `language-file-form` | A language file holds something other than its words: code (a function, a `let`, a side-effect import), a value only running it gives (a call, a computed key, a template with values), or a destructuring `const`. Write the words as literals. |
| `stale-suppression` or `suppression-without-reason` | A `// typedintl-ignore-next-line` that silences nothing (often above a key the types resolve): delete it. Or one without a reason: write it as `// typedintl-ignore-next-line -- why`. |
| `source-parse-error`                                                                   | A source file has a syntax error, so its translation calls were not all checked. Fix the file; `.js`, `.mjs` and `.cjs` files are parsed as JSX.                                |
| `dynamic-key` (info)                                                                   | A key or namespace is computed at runtime and its type gives no finite set of keys, so `check` cannot verify it. Type the variable as a union of keys, or list its prefix in `dynamicPrefixes` or its keys in `ignoreUnused`. See [CLI reference](CLI-Reference#keys-built-from-variables). |
| `Skipping symlink` warning | `check` never follows a symlink out of the project root. It warns only for a symlink it could have read (a file your patterns match, or a directory a pattern reaches into). Point the patterns at the real path, or add the link to `ignore`. Symlinked tool configs are skipped silently. |
| `plural-completeness` for French `one` or Russian `one` with an `=1` branch | `=1` covers a category only when it matches nothing but whole numbers that all have an `=N` branch. French `one` also matches 0 and 1.5 and Russian `one` matches 21, 31 and more, so write the category. |
| `hardcoded-text` on a code sample or a name | Text in `<code>`, `<pre>`, `<kbd>`, `<samp>`, `<style>` and `<script>`, and PascalCase names such as `DateField`, are skipped. Other text needs a catalog key or `// typedintl-ignore-next-line`. |
| `unused-key` for a form code | Add nothing to `ignoreUnused` first: `check` follows constants exported from other files and encoders passed to helpers. See [CLI reference](CLI-Reference#rules). |
| Imported translations are missing                                                      | `typedintl import` leaves untranslated and fuzzy entries out so the fallback locale and `check` still see the gap. Pass `--include-fuzzy` or `--source-fallback` to keep them.  |
| `import` refuses a file of another language | A PO `Language:` or XLIFF `target-language` must name the locale written into (`--locale`, or the `--out` language file's). Import it into the right locale. |

## Security

- **Params are inserted verbatim.** `t("greeting", { name })` does not escape `name`. React escapes the text it renders, but when you build HTML yourself (a string for `innerHTML`, an email template, server-rendered markup outside React), escape the params, or the result, for HTML.
- **Don't call `setLocale` per request on a server.** An intl instance is shared by every request in the process, so `setLocale` in one request changes the locale of the others. Use `i18n.forLocale(locale)` (immutable, cached views), an instance per request, or `<IntlProvider locale>`.
- **Never pass request input as a namespace to a custom `load`.** Namespaces name the modules or files your loader imports or fetches: take them from your code, not from a URL, header or body.
- **Validate the locale segment in Next.js.** The server `setRequestLocale()` throws a `RangeError` (`[typedintl] setRequestLocale(): unsupported locale "xx"`) for a locale the config does not list, so a request for `/xx/about` is a server error unless the layout checks `params.locale` first and calls `notFound()`. See [Integrating with Next.js](Integrating-with-Next.js).
- **Localized links stay on your site.** The standalone server `Link` adds no `/<locale>` prefix when the locale is not a plain path segment, and `withLocale.unsafe` percent-encodes the `?query#hash` it keeps (quotes, `<`, `>`, spaces), so request-derived locales and paths cannot produce a protocol-relative URL or break out of an attribute. See [Next.js reference](Next.js-Reference#link) and [SEO reference](SEO-Reference).
- **The CLI runs project code.** `typedintl check`, `explain` and `gen errors` import `typedintl.config.ts` (and the script configs it `extends`) and the `errors.registry` module, and `check` the `customRules` module; `contract pull` without `--from` imports the lock file's `source` when it is a `.ts`/`.js` module. A config base from a package cannot name a module to import. Treat the config and `errors.registry.lock.json` as trusted code, and do not run the CLI on an untrusted checkout where secrets are available. See [Trust and the project root](CLI-Reference#trust-and-the-project-root).

## Module and compiler setup

**`Cannot find module '@typedintl/core/server' or its corresponding type declarations`.** Subpath exports need a modern resolver. Use `"moduleResolution": "bundler"` (apps with a bundler) or `"node16"` / `"nodenext"` (Node ESM). Message params are typed the same under all three. The legacy `"node"` (node10) resolver ignores `exports` and cannot find any subpath.

**`require() of ES Module` or `Cannot use import statement outside a module`.** typedintl is ESM only; there is no CommonJS build. Use `"type": "module"` or a bundler, and `import` it. (Node 22.12+ can `require()` synchronous ES modules, but the supported way to consume typedintl is `import`.)

**Errors about `Object.hasOwn`, `Array.prototype.at`, `Intl.Segmenter` or similar.** Set `"lib"` to `es2022` or newer (`es2024` is fine). For `Intl.Segmenter` (used by `truncateGraphemes`) also make sure your runtime supports it.

**Peer dependency warnings.** `react`, `next`, `zod` and `@types/react` are optional peers. You only need the ones for subpaths you import: `react` for `@typedintl/core/providers/react`, `next` for `@typedintl/core/providers/next`, and `zod` only if you use the Zod error maps.
