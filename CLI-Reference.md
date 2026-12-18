`@typedintl/cli` provides one binary, `typedintl`, with these commands:

| Command                     | Purpose                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `typedintl check`           | Validate catalogs and source code: missing and unused keys, ICU syntax, parity, hardcoded text.               |
| `typedintl compile`         | Precompile ICU messages for `@typedintl/core/syntax/icu/runtime`, so the ICU parser stays out of your bundle.       |
| `typedintl migrate`         | Convert i18next, next-intl or plain JSON catalogs to ICU, and optionally to `as const` TypeScript modules.    |
| `typedintl export`          | Export a JSON catalog to JSON, PO or XLIFF for translation management systems.                                |
| `typedintl import`          | Import a translated PO, XLIFF or JSON file back into a JSON catalog.                                          |
| `typedintl gen`             | Project an error registry to canonical JSON, a typed TypeScript data module, a Go package or a Python module. |
| `typedintl contract`        | Vendor an error registry with a lock (`pull`), check it for drift in CI (`check`), classify changes (`diff`). |
| `typedintl import-registry` | Convert a registry from another format (`code-list-v3`) to `typedintl/errors-registry@1`.                     |

It is stateless: it reads files, prints diagnostics and exits. It needs Node.js 22.12 or newer and is ESM only. `@typedintl/core` is a peer dependency: the CLI uses the copy installed in your project, so `compile` emits IR for the exact runtime you ship. Source code is analyzed with `oxc-parser`, so it does not need your TypeScript project to compile and it runs in parallel worker threads.

```bash
pnpm add @typedintl/core
pnpm add -D @typedintl/cli
pnpm exec typedintl check
```

Global flags: `-v, --version`, `-h, --help` and `--allow-outside-root` (see [Trust and the project root](#trust-and-the-project-root)). Every command also accepts `-h, --help`.

`oxc-parser` hands each AST over through raw transfer where the platform supports it, which reserves about 6 GiB of virtual memory per thread. On hosts that refuse that (strict memory overcommit, low `ulimit -v`), the first failing parse is retried without raw transfer and the rest of the process does without it. Set `TYPEDINTL_NO_RAW_TRANSFER=1` to never try it; this applies to the CLI and to the build plugins.

## Exit codes

| Code | Meaning                                                                                                                                                                                                                                                                                                                                                                                                             |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0`  | Success (`check` found no errors, and no warnings when `--fail-on-warnings` is set).                                                                                                                                                                                                                                                                                                                                |
| `1`  | `check` reported errors (or warnings with `--fail-on-warnings`), or **no source files matched** and `--allow-empty` was not given. `compile` found invalid ICU, an unparsable catalog or a catalog value it cannot read statically (unless `--allow-dynamic`), or `compile --check` found missing or stale output. `gen errors` found an invalid registry, or `gen errors --check` missing or stale output. `contract check` found drift, `contract diff` a forbidden change or (with `--require-bump`) a too-small bump, `contract pull` / `import-registry` an invalid registry. |
| `2`  | Usage or runtime error: unknown command or option (including an option of another `contract` subcommand), bad option value, invalid config file (including an unknown key or rule ID), unreadable file, `migrate` without `--out`, `--in-place` or `--dry-run`, `compile --cwd` that is not a directory, `import` input that does not parse.                                                                                                                                                                                                             |

An unparsable catalog does not abort `check`: it is reported as an `invalid-catalog` error with its path and position, and the other catalogs are still checked.

## `typedintl check`

```bash
typedintl check [--workspace] [--strict] [options]
```

| Option                  | Default                                                 | Description                                                   |
| ----------------------- | ------------------------------------------------------- | ------------------------------------------------------------- |
| `-c, --config <file>`   | `typedintl.config.{ts,mts,json}` or `.typedintlrc.json` | Config file.                                                  |
| `-f, --format <format>` | `pretty`                                                | `pretty`, `json`, `github` (workflow annotations) or `sarif`. |
| `--cwd <dir>`           | current directory                                       | Project root.                                                 |
| `--default-locale <l>`  | from config (`en`)                                      | Override the default locale.                                  |
| `--fail-on-warnings`    | off                                                     | Exit 1 when warnings are reported.                            |
| `--no-workers`          | off                                                     | Scan files on the main thread.                                |
| `--allow-empty`         | off                                                     | Do not fail when no source files match `include`.             |
| `--verbose`             | off                                                     | Print debug lines to stderr (worker pool use, fallbacks).     |
| `--render-errors`       | off                                                     | Render every error code in every locale (see below).          |
| `--path-prefix <dir>`   | from `GITHUB_WORKSPACE`, else none                      | Prefix `github` and `sarif` paths with the project root relative to the repository root. See [Output formats](#output-formats). |
| `-w, --workspace`       | off                                                     | Check every workspace package that has a typedintl config, each with its own config, as one report. See [Monorepos](#monorepos). Not combinable with `--config`. |
| `--strict`              | off                                                     | Same as `"strict": true`: `dynamic-key`, `hardcoded-text`, `hardcoded-zod-message` and `translator-escape` become errors. |

**No files matched is a failure.** If the `include` patterns match nothing (a typo in a glob, a wrong `--cwd`), `check` exits 1 instead of passing silently, because nothing was checked. Pass `--allow-empty` for packages that legitimately have no source files, such as a catalogs-only package. The same condition is reported as the `no-files` rule.

**Missing catalogs are errors too.** A `catalogs` pattern that matches no file, and a default locale with no catalog file, are reported as `invalid-catalog` errors (the message lists the locales that were found). Without a default-locale catalog the other locales are still compared with each other (`missing-key`), so a `fr.json` and a `de.json` with different keys fail. Running with no config in a directory without `locales/` therefore fails instead of checking `0 locale(s)`.

### Monorepos

`typedintl check --workspace` reads the packages from `pnpm-workspace.yaml` (an indented or unindented `packages:` list) or the root `package.json` `workspaces`, and checks each package that has a typedintl config, with that package's own config, combined into one report:

- file paths are relative to the workspace root, so `github` and `sarif` annotations land on the right files;
- `--format json` adds a `packages` list with each package's counts;
- the run fails when any package fails, or when a package matches no source files (unless `--allow-empty`);
- `--fail-on-warnings`, `--strict` and `--default-locale` apply to every package; `--config` is refused;
- the workspace root is not a package: a config there is not checked by `--workspace` (run `typedintl check` at the root for it);
- a package nested in another (`apps/web/admin` in `apps/web`) is scanned only as its own package, and a catalog several packages load (a shared `packages/i18n`) has its findings reported once, its keys reported unused only when no package that loads it uses them.

Packages are checked one at a time and share one scanner thread pool, so the run costs about the same as checking each package in turn. `checkWorkspace()` does the same from code.

### Rules

Each rule has a default severity that you can override in `rules`.

| Rule                              | Default | What it reports                                                                                                                                                                                                           |
| --------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `missing-key`                     | error   | A key in the default locale that another locale lacks.                                                                                                                                                                    |
| `extra-key`                       | warning | A key in another locale that the default locale does not have (an orphan).                                                                                                                                                |
| `undefined-key`                   | error   | Source code uses a key that the default locale catalog does not define.                                                                                                                                                   |
| `unused-key`                      | warning | A key in the default catalog that no source file references (and no dynamic prefix covers).                                                                                                                               |
| `dynamic-key`                     | info    | A translation call whose key cannot be resolved statically (no static key and no static prefix), or whose translator's namespace is not static (`useTranslations(ns)` with a variable `ns`), or a `formErrors<…>()` encoder whose catalog type is not static. The call is not checked; list its prefix in `dynamicPrefixes` or its keys in `ignoreUnused`. |
| `duplicate-key`                   | error   | A catalog defines the same key twice for a locale: a duplicate JSON key, a dotted key next to the nested one (`"a.b"` and `{ a: { b } }`), or two files for one namespace. Reported at both definitions; the later one wins at runtime. |
| `icu-syntax`                      | error   | A message that is not valid ICU MessageFormat (when `syntax` is `icu`).                                                                                                                                                   |
| `icu-parity`                      | error   | A translation whose placeholders or tags differ from the default locale's message, or that uses an argument as another type: `{d, date, short}` against `{d, number}` (number, plural and selectordinal are numbers, date and time are dates, select is a string; a plain `{x}` accepts any). |
| `plural-completeness`             | warning | A `plural` or `selectordinal` (or i18next `_one`/`_other` key group) that lacks a CLDR category the locale needs, such as `many` for French. A category that exact `=N` branches make unreachable is not required (see below). An error when `other` itself is missing. A `rules` override applies to both. |
| `duplicate-value`                 | warning | Two default-locale keys with the same text, at least `duplicateMinLength` characters long. Candidates to merge.                                                                                                           |
| `missing-param`                   | error   | A `t("key", { … })`, `t("key")` or `<T id="key" params={{ … }} />` call that omits a param the default-locale message uses. See below.                                                                                    |
| `unknown-param`                   | warning | Such a call passes a param the default-locale message does not use (often a typo).                                                                                                                                        |
| `hardcoded-text`                  | warning | Human-facing text written directly in JSX or UI props instead of a catalog.                                                                                                                                               |
| `hardcoded-zod-message`           | warning | A literal message in a zod message slot: `.min(1, "Required")`, `{ message: "…" }` / `{ error: "…" }` on checks and `refine`, `ctx.addIssue({ message: "…" })`, `z.string({ error: "…" })`. Catalog keys, lowercase codes (`"errors.required"`, `"too_short"`) and `msg()` descriptors are left alone. |
| `translator-escape`               | info    | A translator from `useTranslations` / `getTranslations` used as a value: passed as an argument or prop, returned, or put in an object or array. Calls made through it elsewhere are not checked, so call it where it is created and pass strings or `msg()` descriptors. Calls, `t.has` / `t.scope`, aliases and React dependency arrays are fine. |
| `invalid-catalog`                 | error   | A catalog file that cannot be parsed (invalid JSON or TypeScript), a `catalogs` pattern that matches no file, or a default locale without a catalog. An unparsable file's messages are skipped; the rest of the run continues. A UTF-8 BOM is accepted. |
| `source-parse-error`              | error   | A source file has a syntax error, so its translation calls were not (all) checked. Fix the file, or exclude it. `.vue` and `.svelte` files are not parsed: `include` patterns that match them get one error per extension, naming the files. |
| `no-files`                        | warning | No source files matched `include`. (Also makes the exit code 1, unless `--allow-empty`.)                                                                                                                                  |
| `error-message-missing`           | error   | With `errors.registry`: an error code (transport codes excepted) without `<namespace>.<code>.message` in a locale.                                                                                                        |
| `error-message-orphan`            | warning | With `errors.registry`: a message under the error namespace for a code that is not in the registry.                                                                                                                       |
| `error-param-undeclared`          | error   | With `errors.registry`: an error message uses a param its code does not declare.                                                                                                                                          |
| `error-param-optional-in-message` | error   | With `errors.registry`: an error message uses an optional param.                                                                                                                                                          |
| `error-param-type-mismatch`       | error   | With `errors.registry`: an error message formats a param in a way its type does not allow, e.g. `{total, number}` on `money` or `{n, plural}` on a `string`.                                                              |
| `error-enum-label-missing`        | error   | With `errors.registry`: a registry enum value without a label (`<namespace>.enums.<enum>.<value>`) in a locale.                                                                                                           |
| `error-generic-missing`           | warning | With `errors.registry`: `<namespace>.generic.client`, `.generic.server`, `.generic.network` or `<namespace>.support` is missing in a locale.                                                                              |
| `error-title-has-params`          | error   | With `errors.registry`: an error `title` or `action` uses a placeholder. They render without params (degraded problems have none).                                                                                        |
| `error-action-parity`             | error   | With `errors.registry`: an error `action` exists in a locale but not in the default locale (an action exists in every locale or in none).                                                                                 |
| `error-render-failed`             | error   | With `--render-errors`: an error message (or its title or action) throws, renders empty, keeps a `{placeholder}` or renders its own key.                                                                                  |
| `error-registry-invalid`          | error   | The configured `errors.registry` cannot be loaded or is invalid; the other error rules are skipped.                                                                                                                       |

**Rendering error messages** (`--render-errors`). With `errors.registry` configured, every code that has a message is rendered in every locale through the real runtime: `createIntl` with your catalogs and `syntax`, then `createErrorClient(registry).present()`, with a sample value for each param synthesized from its type (integer `3`, number `2.5`, string `"sample"`, the first enum value, two-item lists, `2026-09-30T16:59:59Z`, `2026-09-30`, 90 seconds, 1 MiB, `{ amountMinor: 123456, currency: "USD" }`). It catches what static checks miss, such as an apostrophe that escapes a placeholder in ICU (`'{max}'`). Findings are reported as `error-render-failed`.

The scanner recognizes calls such as `t("key")`, `t(($) => $.a.b)`, `t.list`, `t.map`, `t.match`, `t.scope("ns")`, `msg("key")`, `useTranslations("ns")`, `getTranslations("ns")` and `getTranslations({ locale, namespace: "ns" })`, and the same forms on any object's `t` member: `intl.t("key")`, `i18n.t("key")`, `intl.t.scope("ns")("key")`, `intl.t.list("key")`. `t.scope`, `useTranslations` and `getTranslations` establish namespace scopes that prefix later keys (`useTranslations(intl.loadNamespace("ns"))` is root-scoped). Simple aliases are followed: `const translate = intl.t`, `const nav = intl.t.scope("nav")`, destructuring (`const { t } = intl`, `const { t: tr } = useI18n()`) and renamed imports (`import { t as translate }`). For your own wrappers, list them in `translationFunctions`, as names (`"translate"`) or member paths (`"i18n.translate"`); a translator re-exported under another name (`export { t as translate }`) is followed only when that name is listed. For your own hooks that return a translator like `useTranslations(namespace)`, list them in `translationHooks`. It also reads `<T id="key" />` with a literal `id`.

**What counts as a translator** is decided by name: any function named `t` (a global, an import, a parameter such as a component's `{ t }` prop), any object's `.t`, the names in `translationFunctions` and the results of the hooks in `translationHooks`. So another library's translator called `t` (`i18next.t`, `req.t` from an i18next middleware) is checked against your catalogs too: rename it, or exclude its files.

`.js`, `.mjs` and `.cjs` files are parsed as JSX (React templates put JSX in `.js` files); `.cjs` also allows a top-level `return`. A file with a syntax error is reported as `source-parse-error`, since its calls may not all have been seen.

**Strict preset.** `"strict": true` in the config (or `typedintl check --strict`) reports `dynamic-key`, `hardcoded-text`, `hardcoded-zod-message` and `translator-escape` as errors, so every key is checked and every string a user reads comes from a catalog. Entries in `rules` still win.

Keys and namespaces are resolved when their value is known statically:

- a string literal, a template literal without expressions, a `+` concatenation of static parts, or a `const` bound to one (`const key = "nav.home"; t(key)`);
- every branch of a conditional or logical expression: `t(open ? "menu.close" : "menu.open")` uses both keys, `t(label ?? "fallback")` and `t(a || "b")` use the static side, `t(c && "key")` the right side;
- `messagesOf()` views: `const m = messagesOf(t)` (or of a scoped translator), then `m.home.title()`, `m.status(404)` and a node read without a call (`<Menu labels={m.nav} />`, which uses everything below it). A computed segment (`m.errors[code]`) makes its path a dynamic prefix. Passing the whole view around (`f(m)`) or destructuring it (`const { home } = m`) is not followed.

**Form error codes.** A code passed to a [`formErrors<…>()`](Forms-Reference#formatting-and-the-codec) encoder counts as a use of its full key: `error("required")`, `error.rendered("tooLong", shape)` and `error.raw("tooLong", values)` through `const error = formErrors<LookupPath<CatalogContract, "error.form">>()` use `error.form.required` and `error.form.tooLong`, so form codes need no `ignoreUnused` entry. The key prefix is read from the encoder's type argument:

- `LookupPath<Catalog, "error.form">` (its first argument is the root catalog unless it is a type alias declared in the file);
- `Catalog["error"]["form"]`;
- `typeof en.signup` (the name after `typeof` is the whole catalog, so `typeof en` is the root);
- a type alias of one of these declared in the same file.

Codes are resolved like keys (conditionals, `const` strings, a template's static lead as a dynamic prefix), and a code the namespace does not define is reported as `undefined-key`. An encoder exported from one file and imported in another is followed through relative imports, path aliases (`@/lib/forms`: the alias's first segment is dropped and the rest matched against the end of a scanned file's path) and re-exports (`export { error } from`, `export * from`, barrels). An encoder whose type argument is anything else (an imported type alias, a namespace that is not a literal) is reported as `dynamic-key` (info) and the codes passed to it are not checked, and so is an import that matches encoders of different prefixes. A code kept in a `const` string that another file exports (`export const REASON = "reason.required"`, optionally `as const` or `satisfies …`) is followed to its string, through renamed imports, re-exports and barrels, so `error(REASON)` counts as a use. A constant `check` cannot read is reported as `dynamic-key` (info).

An encoder passed to a named function is followed too. Given `function photoErrors(raise: typeof error, key: "name" | "photo") { raise(`field.${key}.invalid`) }` and a call `photoErrors(createError, "photo")`, the codes the function passes to that parameter count as used in the namespace of every encoder its callers pass, in the same file or through imports. This holds for helpers that only pass the encoder on to another helper, nested, spread into an object or curried (`(raise) => (data) => raise("reason.required")`). A code a helper cannot resolve is reported as `dynamic-key` (info) only once some caller passes it an encoder. An encoder put in an object or imported from another workspace package is not followed.

A template or concatenation with a static lead (`` t(`status.${code}`) ``) records that lead as a dynamic prefix, so keys under it are not reported unused. A key with no static key or prefix is not checked and is reported as `dynamic-key` (info), and so is `useTranslations(ns)` or `getTranslations({ namespace: ns })` with a namespace that is not static: calls through that translator are not checked (nor are calls through `t.scope(ns)` with a dynamic `ns`). Cover those keys with `dynamicPrefixes` or `ignoreUnused`; `// typedintl-ignore-next-line` above the call silences the finding.

**Call-site params** (`missing-param`, `unknown-param`). TypeScript checks params against `as const` TypeScript catalogs, but a JSON import widens every message to `string`, so it cannot. The CLI fills that gap: when a key is a literal and the params argument is absent or a plain object literal, the param names are compared with the placeholders of the default-locale message:

- ICU: every argument, including `plural`, `select` and `selectordinal` names and formatted `{n, number}` / `{d, date}` arguments, plus one renderer per tag (`<link>…</link>` needs `link`, as in the TypeScript types).
- simple: `{name}` placeholders and tags.
- i18next: `{{name}}` (also `{{- name}}` and `{{name, format}}`; `{{user.name}}` needs `user`), and `count` for keys that exist only as plural forms (`items_one`, `items_other`); params from all forms are accepted.

Calls whose params are a variable, contain a spread (`{ ...rest }`) or a computed key are skipped, as are `<T>` elements with a spread attribute. Lower or disable the rules in `rules`, e.g. `"unknown-param": "off"`.

**Plural branches.** `plural-completeness` does not ask for a CLDR category that exact `=N` branches make unreachable. A category counts as covered when, in that locale, it matches only whole numbers that all have an `=N` branch (with `offset:` applied). English and German `one` is covered by `=1`, and Arabic `zero` by `=0`. French `one` also matches 0 and 1.5, and Russian `one` matches 1, 21, 31 and more, so `=1` alone does not cover them and they are still reported. The sets come from `Intl.PluralRules`, probed once per locale.

**Symlinks.** A symlink that leads out of the project root is never followed. The `Skipping symlink` warning appears only when `check` could have read it: a file that the source or catalog patterns match and the ignore list keeps, or a directory that a pattern reaches into. A symlinked tool config such as `.oxfmtrc.json` is skipped silently.

**Hardcoded text** is reported for static text in JSX children and in the props `title`, `placeholder`, `alt`, `label`, `aria-label`, `tooltip`, `helperText` and `errorMessage`. URLs, paths, colors, CSS units, MIME types and identifier-like strings are ignored, as are test files (`*.test.*`, `*.spec.*`, `__tests__`) and the components in `ignoreComponents`. Text inside `<style>`, `<script>`, `<code>`, `<pre>`, `<kbd>` and `<samp>` is skipped, and so is code-like text: a single PascalCase name of two or more words (`DateField`) and lowercase host or path pieces without spaces (`preview.` before `{brand}`). Single words ("Save"), sentences ("Saved.") and bare lowercase words are still reported. Add `// typedintl-ignore-next-line` above a line to suppress a finding.

### Configuration

Put a `typedintl.config.ts` (or `.mts`), `typedintl.config.json` or `.typedintlrc.json` in the project root; the first one found in that order is used. All keys are optional.

A `typedintl.config.ts` is the same file the app imports with `defineI18n({ config })` (see [`defineConfig`](Core-Reference#typedintlconfig)):

```ts
import { defineConfig } from "@typedintl/core/config";

export default defineConfig({
  locales: ["en", "de"], // the first is the default unless defaultLocale is set
  catalogs: "src/i18n/locales/{locale}/{namespace}.ts",
  lazy: ["checkout"], // used by the app; ignored by the CLI
  include: ["src/**/*.{ts,tsx}"],
});
```

The CLI imports it with Node's built-in type stripping, so it needs Node.js 22.18 or newer and erasable TypeScript only (no `enum`, `namespace` or parameter properties). On older Node, the CLI exits with an error suggesting `typedintl.config.json`. (The runtime library and the CLI with a JSON config need only Node.js 22.12.)

**The defaults differ by file type, on purpose.** A TypeScript or JavaScript config follows `defineI18n`: the default locale is the first of `locales` and the syntax is `"simple"`. A JSON config, or no config at all, defaults to `defaultLocale: "en"` and `syntax: "icu"`. Keys of a TypeScript config that the CLI does not read (messages, loaders, persistence) are ignored, since TypeScript already checks their names.

A TypeScript `errors.registry` module is loaded the same way, with the same limits: relative imports need their extension (`./codes.ts`, not `./codes`), and TypeScript cannot be imported from `node_modules`. The CLI says so when an import fails. Otherwise point `errors.registry` at a `.json` registry (`typedintl gen errors --lang json`).

The JSON form:

```json
{
  "defaultLocale": "en",
  "locales": ["en", "fr", "de"],
  "catalogs": ["locales/**/*.{json,ts,mts,js,mjs}"],
  "include": ["src/**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"],
  "exclude": ["**/node_modules/**", "**/dist/**", "**/.tsbuild/**", "**/*.d.ts"],
  "syntax": "icu",
  "dynamicPrefixes": ["errors.", "status"],
  "ignoreUnused": ["legal.", "emails.*", "meta.title"],
  "allowedStrings": ["OK", "typedintl"],
  "ignoreComponents": ["Code", "Pre", "Icon", "Svg"],
  "translationFunctions": ["translate", "i18n.translate"],
  "translationHooks": ["useServerTranslations"],
  "duplicateMinLength": 4,
  "strict": false,
  "failOnWarnings": false,
  "workers": true,
  "compileOut": "src/i18n/icu.compiled.ts",
  "rules": { "unused-key": "off", "extra-key": "error" }
}
```

| Key                                      | Default                                         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `defaultLocale`                          | `"en"` (the first of `locales` in a `typedintl.config.ts`) | The reference locale. Other locales are compared against it.                                                                                                                                                                                                                                                                                                                                                                                    |
| `locales`                                | discovered from catalog paths                   | Locales to expect. Add this to catch a locale whose catalog file is missing entirely.                                                                                                                                                                                                                                                                                                                                                           |
| `catalogs`                               | `["locales/**/*.{json,ts,mts,js,mjs}"]`         | A `{locale}/{namespace}` pattern (`"src/i18n/locales/{locale}/{namespace}.ts"`, `"locales/{locale}.json"`), glob patterns, or a map `{ "en": "locales/en.json", "fr": ["a.json", "b.json"] }` from locale to files. `{locale}` and `{namespace}` may come in either order: locale first (`locales/{locale}/{namespace}.ts`) takes one path segment as the namespace and excludes `index` barrels in that position; namespace first (`locales/{namespace}/{locale}.ts`) takes the folder path as the namespace (`pages/home`), where an `index` folder is a namespace like any other.                                                                                                          |
| `errors`                                 | none                                            | Error contract: `{ "registry": "contract/errors.ts", "namespace": "errors" }`. `registry` is a `.json` registry or a module exporting a `defineErrors` registry (`.ts` is imported with type stripping). With it, keys of the `namespace` section (default `"errors"`) are matched against the registry instead of the source, and the `error-*` rules run. See [Checking catalogs in CI](Error-Contract#checking-catalogs-in-ci). |
| `include`                                | `["src/**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"]`  | Source files to scan for key usage and hardcoded text.                                                                                                                                                                                                                                                                                                                                                                                          |
| `exclude`                                | node_modules, dist, `.tsbuild`, `.d.ts`         | Globs to skip.                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `syntax`                                 | `"icu"` (`"simple"` in a `typedintl.config.ts`) | `"icu"`, `"simple"` or `"i18next"`. Selects the message checks (ICU syntax and parity, or i18next plural suffixes). A TypeScript config without `syntax` is checked as `"simple"`, the syntax `defineI18n` uses without an adapter.                                                                                                                                                                                                             |
| `dynamicPrefixes`                        | `[]`                                            | Key prefixes that are used dynamically. Keys under them are never reported unused.                                                                                                                                                                                                                                                                                                                                                              |
| `ignoreUnused`                           | `[]`                                            | Keys that may stay unused: an exact key, a prefix ending in `.` or `*` (`legal.`, `emails.*`), or a glob.                                                                                                                                                                                                                                                                                                                                       |
| `allowedStrings`                         | `[]`                                            | Texts exempt from `hardcoded-text`.                                                                                                                                                                                                                                                                                                                                                                                                             |
| `ignoreComponents`                       | `["Code", "Pre", "Icon", "Svg"]`                | JSX elements whose text content is not UI copy.                                                                                                                                                                                                                                                                                                                                                                                                 |
| `translationFunctions`                   | `[]`                                            | Extra functions called like `t`: identifiers (`"translate"`) or member paths (`"i18n.translate"`).                                                                                                                                                                                                                                                                                                                                              |
| `translationHooks`                       | `[]`                                            | Extra hook names read like `useTranslations(namespace)`: what they return, or its `t` (`const { t } = getServerTranslations("auth", ctx)`), translates in that namespace.                                                                                                                                                                                                                                                                       |
| `duplicateMinLength`                     | `4`                                             | Shortest value considered for duplicate detection.                                                                                                                                                                                                                                                                                                                                                                                              |
| `strict`                                 | `false`                                         | Same as `--strict`: `dynamic-key`, `hardcoded-text`, `hardcoded-zod-message` and `translator-escape` become errors (`rules` entries still win).                                                                                                                                                                                                                                                                                                  |
| `failOnWarnings`                         | `false`                                         | Same as `--fail-on-warnings`.                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `workers`                                | `true`                                          | `true`, `false`, or a number of worker threads. Workers are used from 500 source files up (below that, starting threads costs more than it saves); the default pool is one thread per CPU minus one, at most 8.                                                                                                                                                                                                                                 |
| `compileOut`                             | `"src/i18n/icu.compiled.ts"`                    | Output of `typedintl compile` (`.ts`, `.mts`, `.cts`, `.js` or `.mjs`).                                                                                                                                                                                                                                                                                                                                                                         |
| `rules`                                  | none                                            | Per-rule severity overrides (`off`, `info`, `warning` or `error`), keyed by rule ID (see [Rules](#rules)), taking precedence over `strict`. This is how to set `duplicate-value` or `hardcoded-text`: the old `duplicateSeverity` and `hardcodedSeverity` keys were removed and are rejected as unknown keys. |

`$schema` is accepted and ignored, for editors.

The file is validated (a UTF-8 BOM is accepted). An unknown severity, a wrong type or a JSON syntax error exits with code 2 and prints one line per problem. A JSON config rejects unknown keys (top level and inside `errors`), so a typo such as `ignoreUnsed` fails instead of being dropped; `rules` keys must be rule IDs in every config, TypeScript included. Each unknown name comes with a suggestion and the list of valid names:

```text
[typedintl] Invalid config typedintl.config.json: rules.unused-key: expected one of "off" | "info" | "warning" | "error"
[typedintl] Invalid config typedintl.config.json: (root): unknown key "ignoreUnsed" (did you mean "ignoreUnused"?); valid keys: …
[typedintl] Invalid config typedintl.config.json: rules: unknown rule "missing-keys" (did you mean "missing-key"?); valid rules: …
```

Source discovery follows symlinked files and directories as long as their target stays inside the project root (symlinks pointing outside it are skipped with a warning). `node_modules`, `.git` and framework caches (`.next`, `.turbo`, `.svelte-kit`, …) are skipped at any depth; `dist`, `build`, `out` and `coverage` only directly under the project root, so `src/**/build` is still scanned.

How locales and namespaces are inferred from paths: with `locales/en.json` the locale is `en`; with `locales/en/common.json` the locale is `en` and the file contributes the namespace `common` (so its keys become `common.*`); an `index` file contributes no namespace. When `locales` is configured, any path segment that equals a configured locale is used. The map form of `catalogs` (`{ "en": "src/features/*/en.json" }`) assigns files to locales explicitly and adds no namespace. TypeScript catalogs are read statically from one file (the `default` export, else the first exported `const`; imports are not followed). `as const`, `satisfies`, parentheses, spreads of local objects, `composeCatalogs(...)`, `variableList(...)` and `errorMessages(registry)({...})` are unwrapped. See [Organizing translations](Organizing-Translations#file-layouts) for the recommended layouts.

### Trust and the project root

`typedintl check` and `typedintl compile` (and `gen errors` with a module registry) **import and run code from the project**: `typedintl.config.ts` and the `errors.registry` module. Treat running them like running `npm test`: do not run the CLI on an untrusted checkout in an environment holding secrets (CI tokens, cloud credentials), for example in a workflow triggered by pull requests from forks. `contract pull` without `--from` runs the lock file's `source` when it is a module, so the lock file is trusted in the same way.

The config and the registry must resolve, through symlinks, inside the workspace root: the nearest ancestor of the project (`--cwd`, default the current directory) with a `pnpm-workspace.yaml`, a `package.json` declaring `workspaces`, or a `.git` directory or file. Outside any workspace, the boundary is the project root. So a registry in a sibling monorepo package (`../api-contract/src/errors.ts`) loads, while a path that leaves the repository, even in a JSON config or through a symlink, is refused before anything is imported. Pass `--allow-outside-root` to load such a file anyway. Modules those files import are not checked.

### Output formats

- **`pretty`** prints one line per diagnostic, `SEVERITY file:line:col (rule) message`, and a summary.
- **`json`** prints the full result, led by `"schemaVersion": 1`: `diagnostics`, `errors`, `warnings`, `infos`, `passed` and `stats` (and `packages` with `--workspace`). The version changes when the shape does.
- **`github`** prints GitHub Actions workflow commands (`::error file=...`), so findings become annotations on the pull request diff.
- **`sarif`** prints a SARIF 2.1.0 log for GitHub code scanning. Result URIs are relative to the `%SRCROOT%` base, which the log declares as the repository root (with its `file://` URI when it is known). See [CI](CI).

Findings carry paths relative to the project root (`--cwd`), but GitHub resolves annotation and SARIF paths against the repository root. So `github` and `sarif` prefix each path with the project's directory: `--path-prefix <dir>` when given, otherwise, under GitHub Actions, the project root relative to `GITHUB_WORKSPACE` (no prefix when the project is outside it), otherwise none. In a monorepo job that runs `typedintl check --cwd apps/web`, annotations therefore point at `apps/web/src/...` without extra flags; outside GitHub Actions pass `--path-prefix apps/web`. `pretty` and `json` keep project-relative paths.

## `typedintl compile`

```bash
typedintl compile [--out <file>] [--check] [--allow-dynamic] [options]
```

Parses every ICU message in the configured catalogs (all locales, same `catalogs` config as `check`) once and writes a module exporting `compiled`, the map from template to the evaluator's IR. Pass it to `createICURuntimeSyntax` from `@typedintl/core/syntax/icu/runtime`, which formats without the ICU parser (about 8.2 KB gzip smaller). See [Precompiling ICU messages](Message-Syntax#precompiling-icu-messages).

| Option                | Default                                                 | Description                                                                             |
| --------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `-c, --config <file>` | `typedintl.config.{ts,mts,json}` or `.typedintlrc.json` | Config file. `syntax` must be `icu`.                                                    |
| `-o, --out <file>`    | `compileOut` (`src/i18n/icu.compiled.ts`)               | Output module. `.ts`/`.mts`/`.cts` is typed; `.js`/`.mjs` also gets a `.d.ts`/`.d.mts`. |
| `--check`             | off                                                     | Write nothing; exit 1 when the output is missing or differs from a fresh compile.       |
| `--allow-dynamic`     | off                                                     | Compile even when catalog values cannot be read statically; list them as warnings.      |
| `--cwd <dir>`         | current directory                                       | Project root. Must be an existing directory (exit 2 otherwise).                         |

Only templates that need parsing are stored (plain strings are formatted without an IR), each once, sorted, so the output is deterministic and diffs cleanly. Invalid ICU makes the command print `file:line:col` errors, write nothing and exit 1. The output starts with a "Generated by" header: commit it (or generate it before building), and exclude it from your formatter, since `--check` compares the content (ignoring CRLF/LF line endings and trailing newlines, so Git `autocrlf` checkouts pass). `--check` reports a missing output as "missing" and a different one as "stale".

**Values it cannot read statically fail the command.** Catalog modules are read without running them, like the build plugins do. A value `compile` cannot see (a computed value, an import from a module that is not a catalog, a re-export from one) would be missing from the output, so each is printed at its `file:line:column` and the command exits 1 without writing; `--check` fails the same way. Make the values static, or pass `--allow-dynamic` to compile the rest and print them as warnings. No catalog file matching `catalogs` is an error too, instead of an empty module.

The IR is produced by the `@typedintl/core` installed in your project (the CLI's peer dependency), and the command prints which one, e.g. `Compiled 12 ICU messages -> src/i18n/icu.compiled.ts (typedintl <version>, IR v1)`. If `createICURuntimeSyntax` rejects the compiled module's version, the CLI that compiled it saw a different `@typedintl/core` than your app: align the versions and re-run `typedintl compile`.

## Build plugins: `@typedintl/cli/vite` and `@typedintl/cli/next`

The bundler counterpart of `typedintl compile`: each catalog module gets its own precompiled IR at build time and the ICU parser leaves the bundle, with nothing generated on disk. App code keeps `icuSyntax` from `@typedintl/core/syntax/icu`. See [Precompiling ICU messages](Message-Syntax#precompiling-icu-messages).

```ts
// Next 15.5+ or 16.4+: export default withTypedintl(config)
import { withTypedintl } from "@typedintl/cli/next";
// Vite 6.4+, 7.3+ or 8.4+: plugins: [typedintl()]
import { typedintl } from "@typedintl/cli/vite";
```

Verified with Next 15.5 on webpack, Next 16.5 on webpack and Turbopack, and Vite 6.4, 7.3 and 8.4.

| Option       | Default                                               | Description                                                                                                                                                                                              |
| ------------ | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `root`       | Vite `root` / `process.cwd()`                         | Directory holding `typedintl.config.ts`, like the CLI's `--cwd`. `catalogs` and `exclude` globs are relative to it. For `next build <dir>`, pass `withTypedintl(config, { root: import.meta.dirname })`. |
| `configPath` | `typedintl.config.{ts,mts,json}`, `.typedintlrc.json` | Config file relative to `root`, like the CLI's `--config`. ICU precompilation requires `syntax: "icu"`. Vite can generate namespace hints with any syntax.                                                                       |
| `precompile` | `true` (Vitest: see below)                            | `false` keeps `@typedintl/core/syntax/icu` (with the parser) and only checks ICU syntax in catalogs.                                                                                                           |
| `exclude`    | `[]`                                                  | Importer globs (such as `"src/admin/**"`) whose `@typedintl/core/syntax/icu` imports keep the full parser, for code that formats messages that are not in a catalog.                                           |

| Bundler          | Catalog transform                                                                                                                                                                                    | Alias of the exact specifier `@typedintl/core/syntax/icu`                                                                                    |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Vite             | `transform` hook (`enforce: "pre"`) for `.ts`/`.js` catalogs; JSON catalogs after `vite:json` (`order: "post"`). Client and SSR                                                                      | `resolveId` to `@typedintl/core/syntax/icu/precompiled`, except for importers in `node_modules`, in the `@typedintl/core` package, or in `exclude` |
| Next (webpack)   | `module.rules` pre-loader `@typedintl/cli/next/loader`, server and client; JSON catalogs through the same loader with `type: "javascript/auto"`                                                      | `resolve.alias["@typedintl/core/syntax/icu$"]`; importers in `node_modules` and `exclude`d importers are rewritten to import the real parser  |
| Next (Turbopack) | Next 16: `turbopack.rules["*"]` with `condition: { all: [{ not: "foreign" }, ...] }`, and `rules["*.json"]` with `as: "*.js"`. Next 15 (no `condition`): one rule per catalog glob, keyed `./<glob>` | `turbopack.resolveAlias["@typedintl/core/syntax/icu"]`; `exclude`d importers as with webpack, and on Next 16 dependencies (`foreign`) that import the specifier. On Next 15 `node_modules` importers get the alias |

The plugins compile with the app's own `@typedintl/core` (resolved from `root`), so the IR always matches the runtime that reads it; a `@typedintl/core` without precompiled-ICU support fails the build with a clear message. An invalid ICU message fails the module with `Invalid ICU message at <file>:<line>:<column>` (the Vite dev overlay shows it). A catalog that cannot be read statically produces a warning and keeps the parser for that module only; one that does not parse produces a warning too (its messages are not precompiled). A CommonJS `.cjs` catalog is left untouched: the plugins report it and turn precompilation off, so its messages still format with the parser. A catalog nested deeper than 64 levels (the runtime's limit) fails the build, naming the key and its `file:line:column`. File names and catalog text in warnings and errors have terminal control characters escaped (`\u001B`). Catalogs above `root` (`../` globs) are precompiled while they stay inside the workspace root (the nearest `pnpm-workspace.yaml`, `package.json` with `workspaces`, or `.git`); if a catalog the globs list cannot be precompiled (outside the workspace, or not a `.ts`/`.js`/`.json` module), the plugins warn and turn precompilation off, so its messages still format. `index` barrels matching the `catalogs` globs are precompiled too.

In Vite, `precompile: "client"` keeps the server parser while precompiling browser catalogs. Since 0.3.0, Vite also generates [namespace preload hints](Split-Namespaces-Reference#preload-hints), even with `precompile: false`. A separate SSR build needs `clientOutDir` pointing at the completed client build.

Under Vitest (`VITEST` set, or Vite's `mode` is `test`), the Vite plugin still precompiles catalogs but does not alias `@typedintl/core/syntax/icu`, so unit tests that format inline messages (`createTestIntl`) keep the parser. Pass `precompile: true` to alias there too.

`withTypedintl` returns a config function (`(phase, { defaultConfig }) => Promise<NextConfig>`) and accepts a config object or function. It keeps your `webpack()` and `turbopack` settings, and merges rules you already have for the same key into an array. The catalog transforms are internal: other bundlers can use `typedintl compile` instead.

## `typedintl migrate`

Convert catalogs into another directory or in place. JSON in, JSON or TypeScript out. The command writes only where you say: pass `--out <dir>`, `--in-place`, or `--dry-run` to preview (without one of them it exits 2).

```bash
typedintl migrate --from i18next --to icu --in locales --out locales-icu --dry-run
typedintl migrate --from i18next --to icu --in locales --out locales-icu
typedintl migrate --from json --to ts --in locales --out src/locales
```

| Option                 | Default                       | Description                                                                                                         |
| ---------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `--from <source>`      | required                      | `i18next`, `next-intl` or `json`.                                                                                   |
| `--to <target>`        | `icu` (`ts` for `json`)       | `icu` writes `.json`; `ts` writes `as const` modules.                                                               |
| `--in <path>`          | `locales/**/*.json`           | A `.json` file or a directory of them.                                                                              |
| `--out <dir>`          | none                          | Output directory. Paths below the input directory are kept: `locales/en/common.json` becomes `<dir>/en/common.json`. |
| `--in-place`           | off                           | Write next to the inputs instead. With `--to icu` this overwrites the input JSON. Not combinable with `--out`.      |
| `--default-locale <l>` | config `defaultLocale`, `en`  | The locale that other `.ts` modules are typed against.                                                              |
| `--layout <l>`         | `auto`                        | `auto`, `locale-first` (`{lng}/{ns}`) or `namespace-first` (`{ns path}/{lng}`). `auto` counts a folder or file name as a locale when it is in the config's `locales`, or, without them, when it is a language CLDR knows under that exact code, so `ui/en.json` is namespace-first. |
| `--dry-run`            | off                           | Print the planned changes without writing.                                                                          |
| `--cwd <dir>`          | current directory             | Project root.                                                                                                       |

What it converts from i18next:

- `{{name}}` and the unescaped `{{- name}}` become `{name}`. `{{x, number}}`, `{{d, date}}`, `{{d, time}}` and `{{d, datetime}}` become `{x, number}` / `{d, date}` / `{d, time}` / `{d, date}`; other formats (`currency(EUR)`, `relativetime`, custom formatters) are dropped with a warning. ICU argument names cannot contain `.` or `-`, so `{{user.name}}` becomes `{user_name}`, with a warning listing each rename (pass the new name at call sites).
- Plural groups: `item_one` / `item_other` (and `_zero`, `_two`, `_few`, `_many`) become one message under the base key, `item: "{count, plural, one {...} other {...}}"`. The selector is always `count`, as in i18next. A set becomes a plural only with an `_other` form and at least one other form; ordinary keys that merely end in `_one` or `_two` are kept as they are, with a note.
- Ordinal groups: `place_ordinal_one` / `place_ordinal_other` become `{count, selectordinal, ...}` under `place`.
- Context variants: `friend_male` / `friend_female` next to a plain `friend` become `friend: "{context, select, male {...} female {...} other {...}}"`, with the base message as `other`.
- When a plain key already uses the base name, the group is written to `<base>_plural`, `<base>_ordinal` or `<base>_context` instead, with a warning; when that key is taken too, to `<base>_plural_2`, `_3` and so on. A migrated group never replaces an existing key.
- Literal `'`, `{` and `}` (and `#` inside plural branches) are escaped for ICU.
- Nesting (`$t(other.key)`) has no ICU equivalent: it is kept as literal text and reported as a warning.

Every i18next and next-intl result is parsed as ICU; a message that does not parse is reported as a warning. next-intl messages are already ICU and are carried over, as are arrays and nested objects.

With `--to ts` the default locale becomes `export const en = {...} as const;` and every other locale becomes `export const fr = {...} as const satisfies LocaleShape<typeof en>;`, which gives you parity checking from the compiler. The locale of each module comes from the `{lng}` directory (`locales/{lng}/{ns}.json`) or the file name (`locales/{lng}.json`). Two inputs that would be written to the same output file are an error, before anything is written. Review the warnings. See [Migrating](Migrating-to-typedintl).

## `typedintl export` and `import`

Round-trip catalogs through translation tools. Nested catalogs are flattened to dotted keys on export and unflattened on import. The round trip is lossless: a key that itself contains a dot (a flat catalog's `"auth.login"`) is exported as `auth\.login`, so import restores the original shape, flat or nested.

```bash
typedintl export --format po --locale fr --in locales/fr.json --out fr.po
typedintl export --format xliff --locale fr --default-locale en --source locales/en.json --in locales/fr.json --out fr.xlf
typedintl import --format po --in fr.po --out locales/fr.json
```

| Export option          | Default                | Description                                          |
| ---------------------- | ---------------------- | ---------------------------------------------------- |
| `--in <file>`          | required               | Catalog JSON to export.                              |
| `-f, --format`         | `po`                   | `json`, `po` or `xliff`.                             |
| `-l, --locale`         | config `defaultLocale` | Locale of the catalog.                               |
| `--default-locale <l>` | config `defaultLocale` | Source locale written into XLIFF.                    |
| `--source <file>`      | none                   | Source-language catalog JSON: reference strings (XLIFF `<source>`, a PO `#. source:` comment), and its keys that the catalog lacks are exported untranslated (PO `msgstr ""`, XLIFF `<target state="needs-translation">`). |
| `--out <file>`         | stdout                 | Write to a file.                                     |

| Import option       | Default  | Description                                                                                                          |
| ------------------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| `--in <file>`       | required | PO, XLIFF or JSON file to import.                                                                                    |
| `-f, --format`      | `po`     | `json`, `po` or `xliff`.                                                                                             |
| `--flat`            | off      | Output flat dotted keys instead of restoring the nesting.                                                            |
| `--include-fuzzy`   | off      | Import PO `#, fuzzy` and XLIFF `needs-review-*` entries as translated.                                               |
| `--source-fallback` | off      | Fill untranslated (and skipped fuzzy) entries with their source text (XLIFF `<source>`, PO `#. source:` comment).    |
| `--out <file>`      | stdout   | Write to a file.                                                                                                     |

`import` refuses input it cannot read, and then writes nothing (exit 2, the existing output untouched): an XLIFF document whose root is not `<xliff version="1.2">` (XLIFF 2.0 is not supported), a PO line that is not a keyword, quoted string or comment (the error gives the line), a non-empty PO file with no entries, JSON that is not an object, and keys that are both a message and a parent (`a` and `a.b`; `--flat` keeps both, and an escaped `a\.b` is not a conflict). An empty file or a header-only PO imports as an empty catalog. PO plural entries (`msgid_plural`, `msgstr[n]`) are not converted to ICU: they are left out and listed in a warning. On export, XLIFF refuses a key, message or source text with a character XML 1.0 cannot carry (a control character other than tab or a line break, a lone surrogate, U+FFFE, U+FFFF), naming the key; PO and JSON export them.

`import` never turns a gap into a translation. Untranslated entries (PO `msgstr ""`; XLIFF units with no or an empty `<target>`, or the state `new`, `needs-translation`, `needs-adaptation` or `needs-l10n`) and fuzzy entries are left out of the catalog and listed in a warning, so a missing translation stays visible to `typedintl check` (`missing-key`) and falls back to another locale at runtime instead of showing an empty or source-language string. Opt in with `--include-fuzzy` and `--source-fallback`.

The workflow around these two commands is described in [Working with translators](Organizing-Translations#working-with-translators). PO output is escaped (a newline in a message cannot start a new PO entry), and XLIFF is built and parsed with a real XML library.

## `typedintl gen errors`

```bash
typedintl gen errors --lang <ts|json|go|py> --registry <file> [--out <file>] [--public] [--check] [options]
```

Projects an [error registry](Error-Contract) (schema `typedintl/errors-registry@1`). The registry is validated first; on issues the command prints one `<file>: <path>: <problem>` line per issue, writes nothing and exits 1.

- `--lang json` writes the canonical projection (sorted keys, defaults filled in, transport codes included), for other repositories and languages, or to serve at `/.well-known/errors.registry.json`.
- `--lang ts` turns a JSON registry into `export const apiErrors = defineErrors({ ... } as const)`, a data module with literal types, for projects where another language owns the registry. It contains no switches or per-code functions.
- `--lang go` writes a Go package: `--out` gets the code from the registry (`Code` constants, enum types, one params struct per code, `New<Code>` and `Field<Code>` constructors, `Registry`), and the same directory gets the static runtime `problem.go` (`Problem`, `FieldError`, wire types, `WriteProblem`) plus `problem_strict.go` and `problem_release.go`. The output is gofmt-clean and uses the standard library only. See [Go backends](Error-Contract-in-Go).
- `--lang py` writes one stdlib-only module for Python 3.11+: `Literal` codes and enums, a `TypedDict` per code, keyword-only constructors, `Problem`, `FieldError` and `problem_response`. See [Python backends](Error-Contract-in-Python).

The Go, Python and TypeScript headers name the contract and its contract hash (`registryHash`, the `sha256` a `contract pull` lock records). Every registry string reaches the generated code as an escaped string literal or a single-line comment with control and bidi characters removed, so a title or description cannot inject code.

| Option              | Default                   | Description                                                                                       |
| ------------------- | ------------------------- | ------------------------------------------------------------------------------------------------- |
| `--lang <lang>`     | required                  | `ts`, `json`, `go` or `py`.                                                                       |
| `--registry <file>` | required                  | A `.json` registry, or a module (`.ts`, `.mts`, `.js`, `.mjs`) exporting one from `defineErrors`. |
| `--out <file>`      | stdout                    | Write to a file. Required for `--lang go`, whose runtime files go next to it.                     |
| `--public`          | off                       | Strip descriptions, owners, extensions and codes marked `"visibility": "internal"`.               |
| `--check`           | off                       | Write nothing; exit 1 when `--out` (or a Go runtime file next to it) is missing or differs from what would be generated (line endings ignored). Needs `--out`. For CI. |
| `--name <id>`       | `apiErrors`               | Name of the generated constant (`--lang ts`).                                                     |
| `--package <name>`  | `apierrors`               | Go package name (`--lang go`).                                                                    |
| `--export <name>`   | the first registry export | Export to read from a module registry.                                                            |
| `--cwd <dir>`       | current directory         | Project root.                                                                                     |

```bash
typedintl gen errors --lang json --public --registry src/contract/errors.ts --out public/errors.registry.json
typedintl gen errors --lang ts --registry errors.registry.json --out src/errors.registry.ts
typedintl gen errors --lang go --package apierrors --registry errors.registry.json --out internal/apierrors/errors_gen.go
typedintl gen errors --lang py --registry errors.registry.json --out app/api_errors.py
typedintl gen errors --lang go --registry errors.registry.json --out internal/apierrors/errors_gen.go --check
```

## `typedintl contract`

```bash
typedintl contract pull [--from <src>] [--from-format <f>] [--out <file>] [--lock <file>] [--gen <lang>:<file>]
typedintl contract check [--out <file>] [--lock <file>] [--against <src>] [--from-format <f>] [--format <format>] [--path-prefix <dir>]
typedintl contract diff <old> <new> [--from-format <f>] [--require-bump] [--format <format>]
```

Keeps a copy of another repository's [error registry](Error-Contract#sharing-the-contract) in sync. A source (`--from`, `--against`, and the two `diff` arguments) is one of:

- a path: a `.json` registry is copied byte for byte; a module registry (`.ts`, `.mts`, `.js`, `.mjs`) is written as its canonical projection. Paths resolve inside the workspace root unless `--allow-outside-root` is given.
- an `https://` URL, for example a backend's `/.well-known/errors.registry.json`. Redirects are followed only to `https`, the body is limited to 10 MB, a request times out after 30 seconds, and URLs with credentials are refused (they would end up in the lock).
- `git+https://<host>/<repo>.git#<path>` or `#<ref>:<path>` (a branch or tag). The file is read from a shallow, sparse clone into a temporary directory, so `git` must be on the `PATH`; private repositories use your git credential helper.

A source may also be a `code-list-v3` registry: a numeric schema `"version": 3` whose codes are a list of `{ code, ... }` objects (often named `registry.public.json`). `--from-format` sets the format of `--from`, `--against` and the `diff` inputs: `auto` (the default) converts a source whose numeric `"version"` is `3` the way [`import-registry --from code-list-v3`](#typedintl-import-registry) does, `code-list-v3` requires one, and `typedintl` reads the source as a canonical registry. The conversion's warnings are printed, and the vendored file is the converted canonical registry.

**`pull`** reads the source, validates it (nothing is written when it has issues; exit 1), writes it to `--out`, generates every `--gen` target from it (`ts:<file>` runs `gen errors --lang ts`, `json:<file>` `--lang json`, `go:<file>[,package=<name>]` `--lang go --out <file>` with the package name (default `apierrors`), `py:<file>` `--lang py`) and writes the lock. Without `--from`, it pulls again from the lock's `source`, which may be a `.ts`/`.js` registry module that the CLI imports and runs: treat the lock file as trusted, like the config, and review changes to it as code.

**`errors.registry.lock.json`**

```json
{
  "source": "git+https://github.com/acme/api.git#contract/errors.registry.json",
  "name": "shop-api",
  "version": "1.3.0",
  "sha256": "9f2c…",
  "targets": [{ "lang": "ts", "out": "src/errors.registry.ts" }],
  "generated": { "src/errors.registry.ts": "sha256:4b1a…" }
}
```

A lock pulled from a converted `code-list-v3` source also records `"sourceFormat": "code-list-v3"`.

`sha256` is the contract hash (`registryHash`): the canonical JSON of the registry (sorted keys, defaults filled in) without documentation: `title`, `description` (at every depth), domain `owner` and `extensions`. Generated Go, Python and TypeScript headers carry the same hash. `targets` records each `--gen` target (`lang`, `out`, Go `package`). `generated` holds the SHA-256 of each generated file, including the Go runtime files (`problem.go`, `problem_strict.go`, `problem_release.go`) written next to a `go:` target.

Every write (here and in every other command) goes to a temporary file that is renamed over the target. A target that is a symlink, or that resolves outside the workspace root through a symlinked directory, is refused before anything is written.

**`check`** exits 1 when the vendored registry is missing or invalid, its hash or `name@version` differs from the lock, a file one of the lock's `targets` generates (runtime files included) is missing, stale (regenerating the target from the vendored registry gives different output) or edited, the lock's `generated` list leaves out a file the targets produce or lists one they do not, or the source's contract hash differs from the vendored copy; the changes are then listed with their class. Documentation-only differences from the source do not fail: they are printed as information. The source is `--against <src>` or, when that is omitted, the lock's `source` if it is a local path that exists. A URL or `git+https` source is never fetched implicitly: pass it with `--against` to compare with it.

**`diff`** classifies every change from `<old>` to `<new>` as `patch`, `minor`, `major` or `forbidden` (the [compatibility table](Error-Contract#versioning)). It exits 1 on a forbidden change and, with `--require-bump`, when `<new>`'s `version` bump is smaller than the strictest change. Before 1.0.0, a minor bump covers major changes and a patch bump covers minor ones.

| Option                | Default                     | Description                                                                                                       |
| --------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `--from <src>`        | the lock's `source`         | Source to pull (`pull`).                                                                                          |
| `--out <file>`        | `errors.registry.json`      | Vendored registry (`pull`, `check`).                                                                              |
| `--lock <file>`       | `errors.registry.lock.json` | Lock file (`pull`, `check`).                                                                                      |
| `--gen <lang>:<file>` | none                        | Generate `ts`, `json`, `go` (`go:<file>,package=<name>`) or `py` from the vendored registry; repeatable (`pull`). |
| `--against <src>`     | the lock's local `source`   | Compare the vendored registry with a source (`check`). URLs are only fetched when passed here.                    |
| `--from-format <f>`   | `auto`                      | `auto`, `typedintl` or `code-list-v3`: the format of `--from`, `--against` and the `diff` inputs.                |
| `--require-bump`      | off                         | Enforce the version bump (`diff`).                                                                                |
| `-f, --format <f>`    | `pretty`                    | `pretty`, `json` or `github` (workflow annotations).                                                              |
| `--cwd <dir>`         | current directory           | Project root.                                                                                                     |

Each subcommand accepts only its own options: `contract check --gen` fails with `Option "--gen" does not apply to "contract check"`. `typedintl contract --help` lists each subcommand's options.

```bash
typedintl contract pull --from https://api.example.com/.well-known/errors.registry.json --gen ts:src/errors.registry.ts
typedintl contract pull --from ../api/errors.registry.json --gen go:internal/apierrors/errors_gen.go,package=apierrors
typedintl contract check --format github
typedintl contract check --against https://api.example.com/.well-known/errors.registry.json
typedintl contract pull --from git+https://github.com/acme/api.git#contracts/registry.public.json --from-format code-list-v3
git show origin/main:errors.registry.json > base.registry.json
typedintl contract diff base.registry.json errors.registry.json --require-bump
```

## `typedintl import-registry`

```bash
typedintl import-registry --from <code-list-v3|typedintl> <file> [--out <file>] [--name <name>] [--contract-version <v>]
```

Converts a registry to the canonical `typedintl/errors-registry@1` JSON and validates it; on issues it prints them, writes nothing and exits 1. `--from typedintl` normalizes a typedintl registry (JSON or module). `--from code-list-v3` maps a schema v3 registry whose codes are a list of `{ code, ... }` objects, see [Adopting a code-list v3 registry](Error-Contract#adopting-a-code-list-v3-registry). `contract pull`, `check` and `diff` read such registries directly too (`--from-format`).

What a `code-list-v3` registry has that typedintl has no field for goes to `extensions["x-code-list"]`, keyed by code: legacy numeric codes, `detail`, original origins (`origin: "auth"` becomes `server`) and unknown fields. A param type with no typedintl equivalent (`uuid`, …) is imported as `string`, with the original type in `extensions["x-code-list"].paramTypes[code][param]`. A duplicate code keeps its first definition, with a warning.

| Option                   | Default                                                        | Description                                                                                                         |
| ------------------------ | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `--from <format>`        | required                                                       | `code-list-v3` or `typedintl`.                                                                                      |
| `--out <file>`           | `errors.registry.json`                                         | Output file.                                                                                                        |
| `--name <name>`          | the registry's `name` field, else `errors`                     | Contract `name`.                                                                                                    |
| `--contract-version <v>` | the registry's `contractVersion`, else `registryVersion`, else `1.0.0` | Contract `version`. A code-list registry's `"version": 3` is its schema version, so without either field every import is `1.0.0` (with a warning) and `contract diff --require-bump` cannot see a bump: pass it. |
| `--cwd <dir>`            | current directory                                              | Project root.                                                                                                       |

## Programmatic use

The `@typedintl/cli` root exports only the functions behind the commands (`checkProject`, `checkWorkspace`, `scanSourceFiles`, `compileProject`, `migrateCatalogs`, `exportCatalog`, `importCatalog`, `generateErrors`, `pullContract`, `checkContract`, `diffRegistries`, `importRegistry`), `formatDiagnostics`, `loadCliConfig`, `parseCliConfig`, `runCli`, `createMemorySourceProvider` / `createDiskSourceProvider` (with the `SourceProvider` interface), `CHECK_RULE_IDS` and their types, which makes it possible to run the checker against an in-memory file set in tests. The scanner, catalog transforms, single formatters and other internals are not exported. The binary and the build plugins are the supported interface.
