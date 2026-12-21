`@typedintl/cli` provides one binary, `typedintl`, with these commands:

| Command                     | Purpose                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `typedintl check`           | Validate catalogs and source code: missing and unused keys, ICU syntax, parity, plurals, hardcoded text.       |
| `typedintl explain`         | Print every key's params and tags as JSON: the contract call sites must meet.                                 |
| `typedintl migrate`         | Convert i18next, next-intl or JSON catalogs to namespace modules, or move an app to namespace imports.        |
| `typedintl export`          | Write a locale's namespace modules (or one catalog) as JSON, PO or XLIFF for translation management systems.  |
| `typedintl import`          | Merge a translated PO, XLIFF or JSON file into the language files, key by key.                                |
| `typedintl gen`             | Project an error registry to canonical JSON, a typed TypeScript data module, a Go package or a Python module. |
| `typedintl contract`        | Vendor an error registry with a lock (`pull`), check it for drift in CI (`check`), classify changes (`diff`). |
| `typedintl import-registry` | Convert a registry from another format (`code-list-v3`) to `typedintl/errors-registry@1`.                     |

It is stateless: it reads files, prints diagnostics and exits. It needs Node.js 22.12 or newer and is ESM only. `@typedintl/core` is a peer dependency of the exact same version: both packages always release together, so upgrade them together (`pnpm add -D @typedintl/cli@<version> && pnpm add @typedintl/core@<version>`); the build plugins use your app's copy, so their output always matches the runtime you ship. Source code is analyzed with `oxc-parser`, so it does not need your TypeScript project to compile and it runs in parallel worker threads. Keys built from variables are resolved by their TypeScript types, with your project's own `typescript` (an optional peer dependency): see [Keys built from variables](#keys-built-from-variables).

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
| `1`  | `check` reported errors (or warnings with `--fail-on-warnings`), or **no source files matched** and `--allow-empty` was not given. `gen errors` found an invalid registry, or `gen errors --check` missing or stale output. `contract check` found drift, `contract diff` a forbidden change or (with `--require-bump`) a too-small bump, `contract pull` / `import-registry` an invalid registry. |
| `2`  | Usage or runtime error: unknown command or option (including an option of another `contract` subcommand), bad option value, invalid config file (including an unknown key or rule ID), unreadable file, `migrate` without `--out`, `--in-place` or `--dry-run`, `migrate` with no JSON catalog to convert, `import` input that does not parse or that it refuses (another language than the target, a conflict, a key it cannot merge). `migrate`, `export` and `import` never exit 1.                                                                                                                                                                                                             |

An unparsable catalog, or a JSON catalog, does not abort `check`: it is reported as an `invalid-catalog` error with its path and position, and the other catalogs are still checked.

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
| `--no-key-types`        | off                                                     | Do not read TypeScript types to resolve keys built from variables (same as `"keyTypes": false`). |
| `--allow-empty`         | off                                                     | Do not fail when no source files match `include`.             |
| `--verbose`             | off                                                     | Print debug lines to stderr (worker pool use, fallbacks).     |
| `--render-errors`       | off                                                     | Render every error code in every locale (see below).          |
| `--files <path...>`     | all files                                               | Report, and fail on, only the findings in these files (a git hook). See [Git hooks, task caches and reports](#git-hooks-task-caches-and-reports). |
| `--catalogs-only`       | off                                                     | Check only the catalogs: scan no source file and turn off the rules that read sources. |
| `--report-file <file>`  | none                                                    | Also write the report to this file, as printed (same `--format`, no colors), whether the check passes or fails. |
| `--print-inputs[=turbo]` | off                                                    | Print the globs the check reads and exit without checking (`=turbo`: as `turbo.json` task `inputs`). |
| `--path-prefix <dir>`   | from `GITHUB_WORKSPACE`, else none                      | Prefix `github` and `sarif` paths with the project root relative to the repository root. See [Output formats](#output-formats). |
| `-w, --workspace`       | off                                                     | Check every workspace package that has a typedintl config, each with its own config, as one report. See [Monorepos](#monorepos). Not combinable with `--config`. |
| `--strict`              | off                                                     | Same as `"strict": true`: `dynamic-key`, `key-types-unread`, `hardcoded-text`, `hardcoded-zod-message` and `translator-escape` become errors. |

**No files matched is a failure.** If the `include` patterns match nothing (a typo in a glob, a wrong `--cwd`), `check` exits 1 instead of passing silently, because nothing was checked. Pass `--allow-empty` for packages that legitimately have no source files, such as a catalogs-only package. The same condition is reported as the `no-files` rule.

**Missing catalogs are errors too.** A `catalogs` pattern that matches no file, and a default locale with no catalog file, are reported as `invalid-catalog` errors (the message lists the locales that were found). Without a default-locale catalog the other locales are still compared with each other (`missing-key`), so a `fr` and a `de` catalog with different keys fail. Running with no config in a directory without `locales/` therefore fails instead of checking `0 locale(s)`.

**Catalogs are TypeScript or JavaScript modules.** A JSON file where the `catalogs` globs look, named for a locale (one the config declares, else a language tag), that no catalog module of the same locale and namespace replaces, is a JSON catalog: `check` reports each one as an `invalid-catalog` error that names the [`typedintl migrate`](#typedintl-migrate) command converting it, and checks the catalog modules as usual. When the project has no catalog modules, it checks nothing else and `--format json` sets `stats.stoppedAtJsonCatalogs`. Other JSON, such as `tsconfig.json`, `package.json` or fixtures, is not a catalog.

### Monorepos

`typedintl check --workspace` reads the packages from `pnpm-workspace.yaml` (an indented or unindented `packages:` list) or the root `package.json` `workspaces`, and checks each package that has a typedintl config, with that package's own config, combined into one report:

- file paths are relative to the workspace root, so `github` and `sarif` annotations land on the right files;
- `--format json` adds a `packages` list with each package's counts;
- the run fails when any package fails, or when a package matches no source files (unless `--allow-empty`);
- `--fail-on-warnings`, `--strict`, `--no-key-types` and `--default-locale` apply to every package; `--config` is refused; `--files` paths are relative to the workspace root;
- the workspace root is not a package: a config there is not checked by `--workspace` (run `typedintl check` at the root for it);
- a package nested in another (`apps/web/admin` in `apps/web`) is scanned only as its own package, and a catalog several packages load (a shared `packages/i18n`) has its findings reported once, its keys reported unused only when no package that loads it uses them.

Packages share one scanner thread pool and are scanned ahead of their checks; each package's check goes on as soon as its TypeScript types are in, so a package waiting for its project leaves the main thread to the others. A failing package fails the run without waiting for the packages after it. `checkWorkspace()` does the same from code.

### Git hooks, task caches and reports

```bash
typedintl check --files src/app.ts locales/en/home.ts   # report only these files
typedintl check --catalogs-only                         # catalogs only, no source scan
typedintl check --print-inputs                          # the globs the check reads
typedintl check --report-file report.txt                # also write the report to a file
```

- `--files` reports, and fails on, only the findings in the files you name, for a pre-commit hook. The whole project is still read. A catalog also reports its namespace's files in the other languages (a changed main-language file puts missing keys in them) and the sources that read the namespace (a removed key is undefined there). A source file also reports the catalogs of the namespaces it reads (a key it stopped reading is unused); one that reads no key reports every catalog its project loads. A catalog that other packages load counts for each of them. A catalog path that no longer exists counts as one, so its other languages are checked. A directory names its files; a path that matches nothing, or lies outside the project, is warned about on stderr. Findings that name no file (project-level) are left out, and a per-locale `catalogs` map is matched by the files it lists only. Pass the paths after the flag, or repeat it.
- `--catalogs-only` scans no source file and turns off the rules that read sources, for a package that holds only copy or a hook where translators edit catalogs. It never starts the TypeScript compiler.
- `--print-inputs` prints the config files and the configs they extend, the files the error registries and the `customRules` module import, the tsconfig files key types read (and what they `extends` or `references`, with the `.d.ts` files), `package.json`, the workspace root's `package.json` and `pnpm-workspace.yaml`, the catalogs and the sources, then the excluded globs as `!` entries, one per line (`--format json` for a list). Paths are relative to `--cwd`, or to the workspace root with `--workspace`. Without `--workspace`, the workspace packages the project depends on follow, written `../../packages/<name>/...`. A tsconfig that extends an installed package keeps `!**/node_modules/**` and is not named. `--print-inputs=turbo` prints them as the entries of a `turbo.json` task's `inputs` (`$TURBO_ROOT$/...` outside the project), so the task runner replays an unchanged check from its cache.
- `--report-file <file>` writes the report as printed (the same `--format`, no colors), whether the check passes or fails.

### Rules

Each rule has a default severity that you can override in `rules`, or for some files in `overrides`. A rule with options takes `[severity, options]` in `rules` (see [Rule options](#rule-options)).

| Rule                              | Default | What it reports                                                                                                                                                                                                           |
| --------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `missing-key`                     | error   | A key in the default locale that another locale lacks.                                                                                                                                                                    |
| `extra-key`                       | warning | A key in another locale that the default locale does not have (an orphan).                                                                                                                                                |
| `undefined-key`                   | error   | Source code uses a key that the default locale catalog does not define.                                                                                                                                                   |
| `undefined-typed-key` | error | A key built from variables (`` `status.${status}` ``, `t(item.labelKey)`) that their TypeScript types allow and the default locale catalog does not define: the call can ask for it. See [Keys built from variables](#keys-built-from-variables). |
| `unused-key`                      | warning | A key in the default catalog that no source file references (and no dynamic prefix covers).                                                                                                                               |
| `dynamic-key` | info | A translation call whose key cannot be resolved, by its syntax or by the TypeScript type of its variables (no static key, no static prefix and no finite type), or whose translator's namespace is not static (`useTranslations(ns)` with a variable `ns`), or a `formErrors<…>()` encoder whose catalog type is not static. The call is not checked; type the variable as a union of keys, or list its prefix in `dynamicPrefixes` or its keys in `ignoreUnused`. |
| `unused-dynamic-key` | info | A key under a key built from variables (`` `status.${status}` ``) that the TypeScript types of the variables never give. Without the types it counts as used, so it is not `unused-key`. |
| `redundant-dynamic-prefix` | info | A `dynamicPrefixes` entry that is not needed: every key under it is read from source without it, such as through a variable whose type gives its keys. Under `--workspace`, a shared package's entry counts the reads of the packages that import its keys. |
| `key-types-unread` | warning | The TypeScript types that keys built from variables need could not be read (a named tsconfig that does not exist, `typescript` not installed, a compiler that fails or exits), so those keys were resolved by their syntax alone and `undefined-typed-key` was not checked. Reported in each file that has such a key; an error under `strict`. |
| `indirect-namespace` | error | A namespace argument (of `useTranslations`, `getTranslations`, `t.scope`, `loadNamespace`, `formErrors`, `bindErrors` or `preload`) that is not the default import of a default-locale namespace module: a string, a re-export from a barrel, a variable or an expression. Projects with namespace modules only. |
| `unused-namespace` | warning | A default-locale namespace module (one that default-exports `defineMessages`) that no checked source file imports. |
| `namespace-member-read` | error | Words read off a namespace import (`checkout.title`): a namespace is a handle; read its words through a translator. |
| `locale-imports-entry` | error | A project with namespace modules lacks the `package.json` `imports` entry `#locales/*` that follows its `catalogs` pattern (or the entry points at another locale), or a workspace package whose namespaces another package imports lacks the matching `exports` entry `./locales/*`. |
| `dependency-locale-missing` | info | An imported workspace package namespace (`@acme/ui/locales/button`) has no catalog for one of the project's locales (nor for a parent of it, so `pt` covers `pt-BR`), so that locale reads the fallback language there. Set it to `warning` or `error` to enforce coverage. |
| `language-file-import` | error | A source file imports a language file by its path (`./locales/en/checkout`, `@acme/ui/locales/en/button`) instead of the namespace's name (`#locales/checkout`, `@acme/ui/locales/button`). |
| `language-file-form` | error | A language file departs from its role's form: the main language default-exports `defineMessages({ ... })` (no options but a literal `{ bundled: true }`), every other one default-exports plain words with `satisfies TranslationOf<typeof ns>` against its own namespace, imported as a type. Every language file holds its words and nothing that runs: no function, class or method (among the words too), `let`, destructuring `const` or other statement, side-effect import, re-export, value `check` cannot read without running it (a call, a computed key, a template with values, a constant that refers to itself, also in a constant the words do not use), or key named `__proto__`, `constructor` or `prototype`. Option `wordsOnly` (see [Rule options](#rule-options)). |
| `orphan-language-file` | error | A language file of another locale checks itself against its namespace (`satisfies TranslationOf`) but the namespace has no main-language file: nothing loads or checks its words. |
| `duplicate-key` | error | A catalog defines the same key twice for a locale: a key written twice in one object literal (the later one wins), a dotted key next to the nested one (`"a.b"` and `{ a: { b } }`), or two files for one namespace; reported at both definitions. Also a namespace's key that lies where a deeper namespace is (`payment` in `checkout` beside the namespace `checkout.payment`): an error where the two collide (a message where the other has words, or a key both define), a warning for keys beside each other, since `export` and `import` cannot tell their words apart. |
| `icu-syntax`                      | error   | A message that is not valid ICU MessageFormat (when `syntax` is `icu`).                                                                                                                                                   |
| `icu-parity`                      | error   | A translation whose placeholders or tags differ from the default locale's message, or that uses an argument as another type: `{d, date, short}` against `{d, number}` (number, plural and selectordinal are numbers, date and time are dates, select is a string; a plain `{x}` accepts any). |
| `plural-completeness`             | warning | A `plural` or `selectordinal` (or i18next `_one`/`_other` key group) that lacks a CLDR category the locale needs, such as `many` for French. A category that exact `=N` branches make unreachable is not required (see below). An error when `other` itself is missing. A `rules` override applies to both. |
| `plural-invalid-category` | warning | A plural branch the locale never picks, such as `few` or `zero` in English or `one` in Japanese (ICU only). Exact `=N` branches are always fine; the categories come from the runtime's `Intl.PluralRules`. |
| `plural-parity` | warning | The default locale's message uses `plural` or `selectordinal` on an argument and a translation prints it as a plain `{count}` next to a word, though its locale has plural forms (ICU only). Not reported for locales with only `other` (ja, zh, th, ko) or whose nouns stay singular after a number (tr, az, kk, ky, uz, tk, hu, ka). |
| `count-without-plural` | off | A count (`count`, `max`, `min`, `total`, `n`, `num`, `*Count`) printed as a plain number right before a word (`Up to {max} characters`) in a locale with plural forms (ICU only). A heuristic: enable it with `"warning"`. |
| `empty-message` | warning | A translation that is empty or whitespace only, in any locale and syntax: it renders as blank text. Turn it off with `overrides` for a file where a blank string is meant. |
| `untranslated` | info | A translation whose text equals the default locale's, from two words up, reading each locale's script (kana is Japanese only; Han shared by Chinese and Japanese is skipped). Options `allow`, `ignore`, `minWords`. |
| `hand-formatted-value` | info | In the default locale, a value written by hand that a format argument should render: a range of two dates joined by a dash, a currency sign or common code beside an amount, a unit word after a number (`{minutes} Minutes left`), a relative time (`{count} days ago`), a year after `©`, a literal date, time or grouped number. Options `locales`, `pluralUnits`, `ignore`. |
| `cjk-latin-spacing` | off | Japanese or Chinese text that spaces Latin words, numbers or placeholders against the style set for its locale (`words`, the default: one space beside a Latin word only; `space`: beside each; `none`). Options `style`, `locales`, `allow`, `latinArgs`, `ignore`. |
| `key-case` | off | A key segment not in the configured case (camelCase by default); the namespace part of a key is not read, nor are i18next plural suffixes. Options `style` (`camelCase`, `PascalCase`, `snake_case`, `kebab-case`), `ignore`. |
| `namespace-size` | off | A namespace (or a catalog file, without namespaces) with more messages than the configured maximum. Option `max` (300). |
| `duplicate-value`                 | warning | Two default-locale keys with the same text, at least `duplicateMinLength` characters long. Candidates to merge.                                                                                                           |
| `missing-param`                   | error   | A `t("key", { … })`, `t("key")` or `<T id="key" params={{ … }} />` call that omits a param the default-locale message uses. See below.                                                                                    |
| `unknown-param`                   | warning | Such a call passes a param the default-locale message does not use (often a typo).                                                                                                                                        |
| `hardcoded-text`                  | warning | Human-facing text written directly in JSX or UI props instead of a catalog.                                                                                                                                               |
| `hardcoded-zod-message`           | warning | A literal message in a zod message slot: `.min(1, "Required")`, `{ message: "…" }` / `{ error: "…" }` on checks and `refine`, `ctx.addIssue({ message: "…" })`, `z.string({ error: "…" })`. Catalog keys, lowercase codes (`"errors.required"`, `"too_short"`) and `msg()` descriptors are left alone. |
| `zod-check-params` | warning | A `params` option given to a zod built-in check (`.min()`, `.max()`, `.email()`, `z.string({ params })`, `z.minLength(n, { params })`, …), which zod drops, so the translated message never sees those values. Pass the values in the message (`msg("key", values)`), or use `.refine()`, `.superRefine()` or `z.custom()`, which keep params. Only a schema's options object on a zod schema is read, under any import name. |
| `translator-escape`               | info    | A translator from `useTranslations` / `getTranslations` used as a value: passed as an argument or prop, returned, or put in an object or array. Calls made through it elsewhere are not checked, so call it where it is created and pass strings or `msg()` descriptors. Calls, `t.has` / `t.scope`, aliases and React dependency arrays are fine. |
| `space-joined-translations` | info | Two translations joined with a typed space (`t(a) + " " + t(b)`, a template, `join(" ")`, JSX), or a translation joined by a space to prose; join them with `joinSentences` from `@typedintl/core/intl`. Reported only in a project with Chinese or Japanese, and not in test files. |
| `suppression-without-reason` | info | A `typedintl-ignore-next-line` comment with no reason: write it after two dashes (`// typedintl-ignore-next-line -- why`). |
| `stale-suppression` | info | A `typedintl-ignore-next-line` comment that silences no finding on its next line, such as one above a key the TypeScript types resolve. |
| `stale-config-entry` | info | A config entry that matches nothing: an `ignoreUnused` or `dynamicPrefixes` entry no default-locale key falls under, a rule option's key glob (an `ignore` list) that matches no key, or a custom rule's `allow` entry that lets no finding through. |
| `invalid-catalog` | error | A catalog file that cannot be parsed (a syntax error, or a module nested too deep to parse safely), a JSON catalog (the message names the `typedintl migrate` command that converts it), a `catalogs` pattern that matches no file, or a default locale without a catalog. An unparsable file's messages are skipped; the rest of the run continues. A UTF-8 BOM is accepted. |
| `source-parse-error`              | error   | A source file has a syntax error, so its translation calls were not (all) checked. Fix the file, or exclude it. `.vue` and `.svelte` files are not parsed: `include` patterns that match them get one error per extension, naming the files. |
| `no-files`                        | warning | No source files matched `include`. (Also makes the exit code 1, unless `--allow-empty`.)                                                                                                                                  |
| `error-message-missing`           | error   | With `errors.registry`: an error code (transport codes excepted) without `<namespace>.<code>.message` in a locale.                                                                                                        |
| `error-message-orphan`            | warning | With `errors.registry`: a message under the error namespace for a code that is not in the registry, a malformed `generic.*` key (a string at `generic.<class>` is told to move under `.message`), or a key an earlier namespace of the list already holds. |
| `error-param-undeclared`          | error   | With `errors.registry`: an error message uses a param its code does not declare.                                                                                                                                          |
| `error-param-optional-in-message` | error   | With `errors.registry`: an error message uses an optional param.                                                                                                                                                          |
| `error-param-type-mismatch`       | error   | With `errors.registry`: an error message formats a param in a way its type does not allow, e.g. `{total, number}` on `money` or `{n, plural}` on a `string`.                                                              |
| `error-enum-label-missing`        | error   | With `errors.registry`: a registry enum that a locale's error messages print (directly or as a list item) has no label (`<namespace>.enums.<enum>.<value>`) for one of its values there. |
| `error-generic-missing`           | warning | With `errors.registry`: `<namespace>.generic.client.message`, `.generic.server.message`, `.generic.network.message` or `<namespace>.support` is missing in a locale. |
| `error-title-has-params`          | error   | With `errors.registry`: an error `title`, `action` or generic copy uses a placeholder other than a context param. They render without code params (degraded problems have none). |
| `error-action-parity`             | error   | With `errors.registry`: an error `action` exists in a locale but not in the default locale (an action exists in every locale or in none).                                                                                 |
| `error-render-failed`             | error   | With `--render-errors`: an error message (or its title or action) throws, renders empty, keeps a `{placeholder}` or renders its own key.                                                                                  |
| `error-registry-invalid`          | error   | The configured `errors.registry` cannot be loaded or is invalid; the other error rules are skipped.                                                                                                                       |

`error-param-type-mismatch` allows a `select` on an enum param (it sees the wire value) and reports a case that is not a value of the enum, or a boolean's `true`, `false` or `other`, in code messages and generic copy alike. `error-param-*` also apply to context params, and every list param `x` adds `{xCount}`.

**Rendering error messages** (`--render-errors`). With `errors.registry` configured, every code that has a message is rendered in every locale through the real runtime: `createIntl` with your catalogs and `syntax`, then `createErrorClient(registry).present()`, with a sample value for each param synthesized from its type (integer `3`, number `2.5`, string `"sample"`, the first enum value, two-item lists, `2026-09-30T16:59:59Z`, `2026-09-30`, 90 seconds, 1 MiB, `{ amountMinor: 123456, currency: "USD" }`). It catches what static checks miss, such as an apostrophe that escapes a placeholder in ICU (`'{max}'`). Findings are reported as `error-render-failed`. Context params get sample values from their types too.

The scanner recognizes calls such as `t("key")`, `t(($) => $.a.b)`, `t.list`, `t.map`, `t.match`, `t.scope("ns")`, `msg("key")`, `useTranslations("ns")`, `getTranslations("ns")` and `getTranslations({ locale, namespace: "ns" })`, and the same forms on any object's `t` member: `intl.t("key")`, `i18n.t("key")`, `intl.t.scope("ns")("key")`, `intl.t.list("key")`. `t.scope`, `useTranslations` and `getTranslations` establish namespace scopes that prefix later keys (`useTranslations(intl.loadNamespace("ns"))` is root-scoped). Simple aliases are followed: `const translate = intl.t`, `const nav = intl.t.scope("nav")`, destructuring (`const { t } = intl`, `const { t: tr } = useI18n()`) and renamed imports (`import { t as translate }`). For your own wrappers, list them in `translationFunctions`, as names (`"translate"`) or member paths (`"i18n.translate"`); a translator re-exported under another name (`export { t as translate }`) is followed only when that name is listed. For your own hooks that return a translator like `useTranslations(namespace)`, list them in `translationHooks`. It also reads `<T id="key" />` with a literal `id`.

**What counts as a translator** is decided by name: any function named `t` (a global, an import, a parameter such as a component's `{ t }` prop), any object's `.t`, the names in `translationFunctions` and the results of the hooks in `translationHooks`. So another library's translator called `t` (`i18next.t`, `req.t` from an i18next middleware) is checked against your catalogs too: rename it, or exclude its files.

`.js`, `.mjs` and `.cjs` files are parsed as JSX (React templates put JSX in `.js` files); `.cjs` also allows a top-level `return`. A file with a syntax error is reported as `source-parse-error`, since its calls may not all have been seen.

**Strict preset.** `"strict": true` in the config (or `typedintl check --strict`) reports `dynamic-key`, `key-types-unread`, `hardcoded-text`, `hardcoded-zod-message` and `translator-escape` as errors, so every key is checked and every string a user reads comes from a catalog. Entries in `rules` and `overrides` still win.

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

A key built from variables is first resolved by the TypeScript types of the variables (see [Keys built from variables](#keys-built-from-variables)). Where the types give no finite set of keys, a template or concatenation with a static lead (`` t(`status.${code}`) ``) records that lead as a dynamic prefix, so keys under it are not reported unused. A key with no static key, prefix or finite type is not checked and is reported as `dynamic-key` (info), and so is `useTranslations(ns)` or `getTranslations({ namespace: ns })` with a namespace that is not static: calls through that translator are not checked (nor are calls through `t.scope(ns)` with a dynamic `ns`). Cover those keys with `dynamicPrefixes` or `ignoreUnused`; `// typedintl-ignore-next-line -- reason` above the call silences the finding.

**Call-site params** (`missing-param`, `unknown-param`). TypeScript checks params where a call's catalog type is known; the CLI checks them from the catalogs themselves, so JavaScript files and calls the types do not see are covered too. When a key is a literal and the params argument is absent or a plain object literal, the param names are compared with the placeholders of the default-locale message:

- ICU: every argument, including `plural`, `select` and `selectordinal` names and formatted `{n, number}` / `{d, date}` arguments, plus one renderer per tag (`<link>…</link>` needs `link`, as in the TypeScript types).
- simple: `{name}` placeholders and tags.
- i18next: `{{name}}` (also `{{- name}}` and `{{name, format}}`; `{{user.name}}` needs `user`), and `count` for keys that exist only as plural forms (`items_one`, `items_other`); params from all forms are accepted.

Calls whose params are a variable, contain a spread (`{ ...rest }`) or a computed key are skipped, as are `<T>` elements with a spread attribute. Lower or disable the rules in `rules`, e.g. `"unknown-param": "off"`.

**Plural branches.** `plural-completeness` does not ask for a CLDR category that exact `=N` branches make unreachable. A category counts as covered when, in that locale, it matches only whole numbers that all have an `=N` branch (with `offset:` applied). English and German `one` is covered by `=1`, and Arabic `zero` by `=0`. French `one` also matches 0 and 1.5, and Russian `one` matches 1, 21, 31 and more, so `=1` alone does not cover them and they are still reported. The sets come from `Intl.PluralRules`, probed once per locale.

**Symlinks.** A symlink that leads out of the project root is never followed. The `Skipping symlink` warning appears only when `check` could have read it: a file that the source or catalog patterns match and the ignore list keeps, or a directory that a pattern reaches into. A symlinked tool config such as `.oxfmtrc.json` is skipped silently.

**Hardcoded text** is reported for static text in JSX children and in the props `title`, `placeholder`, `alt`, `label`, `aria-label`, `tooltip`, `helperText` and `errorMessage`. URLs, paths, colors, CSS units, MIME types and identifier-like strings are ignored, as are test files (`*.test.*`, `*.spec.*`, `__tests__`) and the components in `ignoreComponents`. Text inside `<style>`, `<script>`, `<code>`, `<pre>`, `<kbd>` and `<samp>` is skipped, and so is code-like text: a single PascalCase name of two or more words (`DateField`) and lowercase host or path pieces without spaces (`preview.` before `{brand}`). Single words ("Save"), sentences ("Saved.") and bare lowercase words are still reported. Add `// typedintl-ignore-next-line -- reason` above a line to suppress a finding.

**Suppressing findings.** `// typedintl-ignore-next-line -- reason` (or `{/* typedintl-ignore-next-line -- reason */}` in JSX) silences the source findings on the next line: `hardcoded-text`, `hardcoded-zod-message`, `translator-escape`, `dynamic-key`, `undefined-typed-key` and `space-joined-translations`. A translation call written over several lines is silenced by a comment above its first line or above the line of its key. The directive must open the comment (a JSDoc-style `*` may come first), so a comment that only mentions it silences nothing. Give the reason after `--`: a comment without one is reported as `suppression-without-reason`, and one that silences nothing as `stale-suppression`. Catalog findings are not silenced by comments; use `rules`, `overrides` or a rule's options.

**Copy rules.** `empty-message`, `plural-invalid-category` and `plural-parity` are warnings, so they fail a check only with `--fail-on-warnings`; raise one to an error once your catalogs pass it. `plural-completeness` and `plural-invalid-category` take their categories from the runtime's `Intl.PluralRules`, so they follow the ICU data of the Node that runs `check` (with Node 24's, Italian, Spanish and French also ask for `many`; turn the rule down for those locales in `overrides` if you never write it). A locale code the runtime has no plural data for (`jp`, `cn`) is skipped. `count-without-plural` skips units and qualifiers after the count (`MB`, `percent`, `in stock`), English participles (`{count} selected`), `{n} of {total}`, an argument already pluralised, and a translation whose default-locale message is not reported.

### Rule options

```ts
// typedintl.config.ts
import { defineConfig } from "@typedintl/core/config";

export default defineConfig({
  locales: ["en", "ja", "th"],
  rules: {
    untranslated: ["warning", { allow: ["GitHub", "OK"], ignore: ["legal.*"] }],
    "cjk-latin-spacing": ["warning", { style: { ja: "words" }, latinArgs: ["appName"] }],
    "hand-formatted-value": ["info", { locales: ["en", "th"] }],
    "key-case": "warning",
    "language-file-form": ["error", { wordsOnly: true }],
  },
  overrides: [{ files: ["src/admin/**"], rules: { "hardcoded-text": "warning" } }],
});
```

| Rule                   | Options                                                                                                                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `untranslated`         | `allow` (texts that may match, such as brand names and codes), `ignore` (keys), `minWords` (fewest words reported, 2).                                                                                                            |
| `hand-formatted-value` | `locales` (locales to read besides the default; Thai units, the `น.` clock suffix and the `พ.ศ.` era are read wherever Thai is), `pluralUnits` (also report a unit word or relative time a plural branch spells out, `# minutes`), `ignore` (keys). |
| `cjk-latin-spacing`    | `style` (`"words"`, `"space"` or `"none"`, or a map from locale to one), `locales`, `allow`, `latinArgs` (placeholders whose value is always a Latin word, spaced like one: `{appName} の`), `ignore` (keys). A digit inside a Latin word (`3D`, `UTF-8`, `360p`) is part of the word, and `C++` is a word. |
| `key-case`             | `style` (`"camelCase"`, `"PascalCase"`, `"snake_case"` or `"kebab-case"`), `ignore` (keys).                                                                                                                                       |
| `namespace-size`       | `max` (300).                                                                                                                                                                                                                    |
| `language-file-form`   | `wordsOnly`: a language file holds only type imports, `defineMessages` from `@typedintl/core` and its words written inline in the default export, all strings (no named `const`, spread, `as const`, other value import, number, boolean or `null`). Its type is `LanguageFileFormOptions` in `@typedintl/core/config`. |

A misspelt option is a config error, and so is `[severity, options]` for a rule without options. `overrides` set a severity only. Key lists (`ignore`) take an exact key, a prefix ending in `.` or `*`, or a glob; a glob that matches no key is reported by `stale-config-entry`. The option types are `CheckRuleOptions` in `@typedintl/core/config`.

### Keys built from variables

A key that is not written out in the call is resolved by the TypeScript type of its variables. When the type is a finite set of strings, every key it gives counts as used and is checked against the catalog:

```ts
const FEATURES = [
  { titleKey: "features.search.title" },
  { titleKey: "features.share.title" },
] as const;

type Translate = (key: string) => string;

export function labels(
  t: Translate,
  kind: "active" | "inactive",
  messageKey: "billing.plan" | "billing.seat",
) {
  return [
    ...FEATURES.map((feature) => t(feature.titleKey)), // both keys are used
    t(`status.${kind}`), // status.active and status.inactive
    t(`${messageKey}.title`), // billing.plan.title and billing.seat.title
  ];
}
```

Unions, template literal types, `keyof typeof` a const object, indexed access, constrained generics and function return types are followed, through `useTranslations(ns)` and `getTranslations(ns)` translators too. A key whose type is a union the code lists is read even when it holds every key of its translator: the items of a const array (`(typeof SCRIPT_KEYS)[number]`), a union of literals, or a key built from unions that `t.has(key)` narrows. `check` reads your project's own `typescript` (5, 6 or 7, an optional peer dependency) and the nearest `tsconfig.json` (a `tsconfig` that names a directory reads the `tsconfig.json` inside it, as `tsc -p` does). TypeScript 7 starts with the run and opens the projects in its own process while the files are scanned; TypeScript 5 and 6 load in the check's process only once a scan finds a key built from variables, so a project without such keys never loads them.

- A key the type allows that the catalog lacks is `undefined-typed-key`, an error. It is a rule of its own, so `rules` can set it apart from `undefined-key`, and `// typedintl-ignore-next-line -- reason` above the call (or above its key, in a call written over several lines) silences it for a key the app adds another way.
- A type assertion on such a key (``t(`status.${kind}` as Key)``, `<Key>`, `satisfies Key`) is accepted without checking the key.
- A translator handed in has the caller's namespace, so its keys are not read by type: a parameter or prop (`function Row({ t, kind })`, `props.t(kind)`, `const { t } = props`), a class's `this.t`, or the `t` of what a function other than a translation hook or a typedintl factory returns. Read by type are the `t` of a translation hook, of anything at the top of a module (`export const { t } = createIntl(…)`), of an imported or module-level object (`intl.t`, also a local copy such as `const { intl } = i18n`), and of what a typedintl factory makes, in a function too (`const intl = createIntl(…); intl.t(key)`, `defineI18n(…).intl.t`), imported directly or through a file of the app that re-exports it.
- A plain `string`, or a key typed by the words (a type a generic derives such as `LeafPaths<Catalog>`, a helper's `key: MessageKey`, `keyof typeof` a catalog's words, an untyped destructured binding), reads no key in particular and stays `dynamic-key`. A template with static text before the variable still counts every key under that text as used.
- A key under such a template that the types never give (a `status.archived` above) is `unused-dynamic-key`, at info.
- `dynamicPrefixes` still marks every key under a prefix as used. An entry the types cover is `redundant-dynamic-prefix`, at info.
- When the types cannot be read (a named tsconfig that does not exist, `typescript` not installed, a compiler that fails or exits), the keys are resolved by their syntax alone and `key-types-unread` is reported in each file that has such a key, a warning that `strict` makes an error.
- On TypeScript 7, a file that no project of the tsconfig includes is not read by type: `check` names such files in one notice on stderr and resolves their keys by syntax. Add them to the tsconfig's `include`. Key types on TypeScript 7 use its `typescript/unstable/async` API, tested on 7.0.2.

`"keyTypes": false` (or `--no-key-types`) turns the types off, and `"tsconfig"` names a tsconfig other than the nearest one. `--catalogs-only` never starts the compiler.

### Custom rules

`customRules` names a module of your own message rules, relative to the config. Only `typedintl check` imports it (an ES or CommonJS module, TypeScript through Node's type stripping), so the rules never reach the app's bundle, though the app imports the same config. A rule is `{ id, severity?, locales?, allow?, check }`. `check` is synchronous and gets every message: its locale, key, namespace, text, arguments, the default locale's message and its position. It returns nothing, a message, a list of them, or `{ message, severity, match }`. A rule's ID is `scope/name`; set it in `rules` and `overrides` like a built-in one, and a `rules` entry for a `scope/name` the module does not declare is a config error. `locales` limits the locales it reads. `allow` lists exceptions: each entry gives keys (exact, a prefix ending in `.` or `*`, or a glob), optionally the finding `matches` it lets through, and a required `reason`; an entry that lets no finding through is reported by `stale-config-entry`.

```ts
// typedintl.rules.ts
import type { CustomCheckRule } from "@typedintl/core/config";

export default [
  {
    id: "app/no-exclamation",
    severity: "warning",
    check: ({ text }) => (text.includes("!") ? "drop the exclamation mark" : undefined),
  },
  {
    id: "app/no-vendor-names",
    allow: [{ keys: ["billing.connect*"], matches: ["Stripe"], reason: "The account they connect." }],
    check: ({ text }) =>
      [...text.matchAll(/\b(?:Stripe|PayPal)\b/gu)].map(([name]) => ({
        message: `names ${name}: say what happens, not who does it`,
        match: name,
      })),
  },
] satisfies CustomCheckRule[];
```

A rule that throws is reported once, at the first message it threw on, with its stack and the rule's severity, and does not run again in that check; so is a rule that returns a promise. A config base from a package cannot set `customRules` (see [Shared bases](#shared-bases)).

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
  "catalogs": ["locales/**/*.{ts,mts,js,mjs}"],
  "include": ["src/**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"],
  "exclude": ["**/node_modules/**", "**/dist/**", "**/.tsbuild/**", "**/*.d.ts"],
  "syntax": "icu",
  "dynamicPrefixes": ["errors.", "status"],
  "keyTypes": true,
  "ignoreUnused": ["legal.", "emails.*", "meta.title"],
  "allowedStrings": ["OK", "typedintl"],
  "ignoreComponents": ["Code", "Pre", "Icon", "Svg"],
  "translationFunctions": ["translate", "i18n.translate"],
  "translationHooks": ["useServerTranslations"],
  "duplicateMinLength": 4,
  "strict": false,
  "failOnWarnings": false,
  "workers": true,
  "rules": { "unused-key": "off", "extra-key": "error", "untranslated": ["warning", { "minWords": 3 }] },
  "overrides": [{ "files": ["src/admin/**"], "rules": { "hardcoded-text": "off" } }]
}
```

| Key                                      | Default                                         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `extends` | none | A base config, or a list of them, that this one extends: a path relative to the file or a package's file (`"@acme/i18n/typedintl.json"`). See [Shared bases](#shared-bases). |
| `requiredLocales` | none | Locales `locales` must list: a floor an extending config may add to but not drop. A config whose `locales` omit one fails to load (`locales omits "th", which requiredLocales lists`). |
| `defaultLocale`                          | `"en"` (the first of `locales` in a `typedintl.config.ts`) | The reference locale. Other locales are compared against it.                                                                                                                                                                                                                                                                                                                                                                                    |
| `locales`                                | discovered from catalog paths                   | Locales to expect. Add this to catch a locale whose catalog file is missing entirely.                                                                                                                                                                                                                                                                                                                                                           |
| `catalogs` | `["locales/**/*.{ts,mts,js,mjs}"]` | A `{locale}/{namespace}` pattern (`"src/i18n/locales/{locale}/{namespace}.ts"`), glob patterns, a list of `{ "pattern": … }` layouts, or a map `{ "en": "locales/en.ts", "fr": ["a.ts", "b.ts"] }` from locale to files. `{locale}` and `{namespace}` may come in either order: locale first (`locales/{locale}/{namespace}.ts`) takes one path segment as the namespace and excludes `index` barrels in that position; namespace first (`locales/{namespace}/{locale}.ts`) takes the folder path as the namespace (`pages/home`), where an `index` folder is a namespace like any other. Catalogs are TypeScript or JavaScript modules; a JSON file here is reported as a JSON catalog (`invalid-catalog`). A project that only reads another package's namespaces sets `[]`. |
| `errors`                                 | none                                            | Error contract: `{ "registry": "contract/errors.ts", "namespace": "errors" }`; `namespace` may be a list (each key read from the first namespace that has it), and `errors` may be a list of `{ registry, namespace }` for several APIs. `registry` is a `.json` registry or a module exporting a `defineErrors` registry (`.ts` is imported with type stripping). With it, keys of the `namespace` section (default `"errors"`) are matched against the registry instead of the source, and the `error-*` rules run. See [Checking catalogs in CI](Error-Contract#checking-catalogs-in-ci). |
| `include`                                | `["src/**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"]`  | Source files to scan for key usage and hardcoded text.                                                                                                                                                                                                                                                                                                                                                                                          |
| `exclude`                                | node_modules, dist, `.tsbuild`, `.d.ts`         | Globs to skip.                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `syntax`                                 | `"icu"` (`"simple"` in a `typedintl.config.ts`) | `"icu"`, `"simple"` or `"i18next"`. Selects the message checks (ICU syntax and parity, or i18next plural suffixes). A TypeScript config without `syntax` is checked as `"simple"`, the syntax `defineI18n` uses without an adapter.                                                                                                                                                                                                             |
| `dynamicPrefixes`                        | `[]`                                            | Key prefixes that are used dynamically. Keys under them are never reported unused. Keys built from variables with finite types need no entry (see [Keys built from variables](#keys-built-from-variables)).                                                                                                                                                                                                                                                                                                                                                              |
| `keyTypes` | `true` | Resolve keys built from variables by their TypeScript types, with the project's own `typescript`. `false` resolves them by syntax alone, as `--no-key-types` does. |
| `tsconfig` | the nearest `tsconfig.json` | The tsconfig key types read, relative to the project root; a directory reads the `tsconfig.json` inside it. |
| `ignoreUnused`                           | `[]`                                            | Keys that may stay unused: an exact key, a prefix ending in `.` or `*` (`legal.`, `emails.*`), or a glob.                                                                                                                                                                                                                                                                                                                                       |
| `allowedStrings`                         | `[]`                                            | Texts exempt from `hardcoded-text`.                                                                                                                                                                                                                                                                                                                                                                                                             |
| `ignoreComponents`                       | `["Code", "Pre", "Icon", "Svg"]`                | JSX elements whose text content is not UI copy.                                                                                                                                                                                                                                                                                                                                                                                                 |
| `translationFunctions`                   | `[]`                                            | Extra functions called like `t`: identifiers (`"translate"`) or member paths (`"i18n.translate"`).                                                                                                                                                                                                                                                                                                                                              |
| `translationHooks`                       | `[]`                                            | Extra hook names read like `useTranslations(namespace)`: what they return, or its `t` (`const { t } = getServerTranslations("auth", ctx)`), translates in that namespace.                                                                                                                                                                                                                                                                       |
| `duplicateMinLength`                     | `4`                                             | Shortest value considered for duplicate detection.                                                                                                                                                                                                                                                                                                                                                                                              |
| `strict`                                 | `false`                                         | Same as `--strict`: `dynamic-key`, `hardcoded-text`, `hardcoded-zod-message` and `translator-escape` become errors (`rules` entries still win).                                                                                                                                                                                                                                                                                                  |
| `failOnWarnings`                         | `false`                                         | Same as `--fail-on-warnings`.                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `workers`                                | `true`                                          | `true`, `false`, or a number of worker threads. Workers are used from 500 source files up (below that, starting threads costs more than it saves); the default pool is one thread per CPU minus one, at most 8.                                                                                                                                                                                                                                 |
| `rules` | none | Per-rule settings keyed by rule ID (see [Rules](#rules)) or custom rule `scope/name`: a severity (`off`, `info`, `warning` or `error`), or `[severity, options]` for a rule with options (see [Rule options](#rule-options)). Takes precedence over `strict`. |
| `overrides` | `[]` | `[{ "files": [globs], "rules": { … } }]`: rule severities for the findings in some files (globs relative to the project root). The last matching entry that sets a rule wins over `rules`. Severities only, no options. |
| `customRules` | none | A module of your own message rules, relative to the config. See [Custom rules](#custom-rules). |

`$schema` is accepted and ignored, for editors.

The file is validated (a UTF-8 BOM is accepted). An unknown severity, a wrong type or a JSON syntax error exits with code 2 and prints one line per problem. A JSON config rejects unknown keys (top level and inside `errors`), so a typo such as `ignoreUnsed` fails instead of being dropped; `rules` keys must be rule IDs (or `scope/name` custom rules) in every config, TypeScript included, and in a TypeScript config `defineConfig` refuses a field a config does not have as a type error. Each unknown name comes with a suggestion and the list of valid names:

```text
[typedintl] Invalid config typedintl.config.json: rules.unused-key: expected one of "off" | "info" | "warning" | "error"
[typedintl] Invalid config typedintl.config.json: (root): unknown key "ignoreUnsed" (did you mean "ignoreUnused"?); valid keys: …
[typedintl] Invalid config typedintl.config.json: rules: unknown rule "missing-keys" (did you mean "missing-key"?); valid rules: …
```

Source discovery follows symlinked files and directories as long as their target stays inside the project root (symlinks pointing outside it are skipped with a warning). `node_modules`, `.git` and framework caches (`.next`, `.turbo`, `.svelte-kit`, …) are skipped at any depth; `dist`, `build`, `out` and `coverage` only directly under the project root, so `src/**/build` is still scanned.

How locales and namespaces are inferred from paths: with `locales/en.ts` the locale is `en`; with `locales/en/common.ts` the locale is `en` and the file contributes the namespace `common` (so its keys become `common.*`); an `index` file contributes no namespace. When `locales` is configured, any path segment that equals a configured locale is used. The map form of `catalogs` (`{ "en": "src/features/*/en.ts" }`) assigns files to locales explicitly and adds no namespace. Catalog modules are read statically from one file, without running them (the `default` export, also `export { words as default }`, else the first exported `const`; imports are not followed). `defineMessages(...)`, `as const`, `satisfies`, parentheses, spreads of local objects, `composeCatalogs(...)`, `variableList(...)` and `errorMessages(registry)({...})` are unwrapped; a value that only running the module gives is reported by `language-file-form`. A module nested deep enough to crash the parser is parsed first in a separate process and, if it does not parse there, is reported as `invalid-catalog`. See [Organizing translations](Organizing-Translations#file-layouts) for the recommended layouts.

**Client context for a pulled error registry.** A registry from `contract pull` or `import-registry` is the server's, so it declares no context params: values only the client knows, such as a product name, a limit, or whether the screen holds unsaved work. Declare them in a client registry that extends it. Point `errors.registry` at that module, so the error client and `typedintl check` read the same params:

```ts
// src/errors/api-errors.ts
import { defineErrors } from "@typedintl/core/errors/registry";

// Written by: typedintl contract pull --gen ts:src/errors/api-errors.ts
export const apiErrors = defineErrors({ name: "shop-api", version: "1.3.0", domains: [], codes: {} });

// src/errors/client-errors.ts
import { defineErrors, p } from "@typedintl/core/errors/registry";
import { apiErrors } from "./api-errors";

export const clientErrors = defineErrors({
  name: apiErrors.name,
  version: apiErrors.version,
  domains: [],
  extends: [apiErrors],
  codes: {},
  context: { productName: p.string(), unsavedWork: p.boolean() },
});
// typedintl.config.ts: errors: { registry: "src/errors/client-errors.ts", namespace: "errors" }
```

Context params are not part of the contract hash. A registry that extends one other keeps its `extensions`. So the client registry has the server's name, version, extensions and hash, and `contract check`, `contract diff` and the `Typedintl-Contract` skew check still match.

### Shared bases

A workspace states its locales and rules once and each package extends them. A JSON config, or a TypeScript one only the CLI reads, names its bases with `"extends"`; in a TypeScript config the app also reads, `extendConfig(base, { … })` from `@typedintl/core/config` combines them so the app and the CLI see the same result. Later bases win over earlier ones, and the config over all of them. Values are replaced, except `rules` and `errors` (merged key by key), `overrides` (the base's first, so the config's win) and `requiredLocales` (united). Paths in a base (`catalogs`, `include`) are relative to the package that extends it, not to the base file. A base may sit anywhere inside the workspace; one outside it needs `--allow-outside-root`. Keys named `__proto__`, `constructor` or `prototype` are dropped when configs are combined. `defineConfig({ extends: "./typedintl.base.ts", … })` may leave `locales`, and any other field, to its bases; only the CLI and the build plugins read `extends`, so `defineI18n({ config })` takes a config with its own `locales`, as `extendConfig` gives. The Vite and Next plugins read `extends` and `requiredLocales` too: the Vite dev server restarts, and Next reloads its setup, when a base named by `extends` changes.

```json
{ "extends": "../../typedintl.base.json", "locales": ["en", "de", "fr"] }
```

A base from a package (an `extends` that is no `./` or `../` path, a path into `node_modules`, also through a symlink, and any file such a base extends) cannot name a module for typedintl to import: `customRules`, an `errors` registry that is a script, and an `extends` of a `.ts`, `.mjs` or other script config are refused there, with an error that says to name the module in your own config. So extending a package's JSON config runs none of its code, and a package's `.ts` or `.mjs` base runs only when your own config names it in `extends`.

### Trust and the project root

`typedintl check`, `explain` and `gen errors` (with a module registry) **import and run code from the project**: `typedintl.config.ts` and the script configs it `extends`, the `errors.registry` module, and (for `check`) the `customRules` module. Treat running them like running `npm test`: do not run the CLI on an untrusted checkout in an environment holding secrets (CI tokens, cloud credentials), for example in a workflow triggered by pull requests from forks. `contract pull` without `--from` runs the lock file's `source` when it is a module, so the lock file is trusted in the same way. A local checkout as a contract source is read with `git`, which runs without the repository variables of the environment (`GIT_DIR`, `GIT_WORK_TREE` and the like).

The config and the registry must resolve, through symlinks, inside the workspace root: the nearest ancestor of the project (`--cwd`, default the current directory) with a `pnpm-workspace.yaml`, a `package.json` declaring `workspaces`, or a `.git` directory or file. Outside any workspace, the boundary is the project root. So a registry in a sibling monorepo package (`../api-contract/src/errors.ts`) loads, while a path that leaves the repository, even in a JSON config or through a symlink, is refused before anything is imported. Pass `--allow-outside-root` to load such a file anyway. Modules those files import are not checked.

### Output formats

- **`pretty`** prints one line per diagnostic, `SEVERITY file:line:col (rule) message`, and a summary.
- **`json`** prints the full result, led by `"schemaVersion": 1`: `diagnostics`, `errors`, `warnings`, `infos`, `passed` and `stats` (and `packages` with `--workspace`). The version changes when the shape does.
- **`github`** prints GitHub Actions workflow commands (`::error file=...`), so findings become annotations on the pull request diff.
- **`sarif`** prints a SARIF 2.1.0 log for GitHub code scanning. Result URIs are relative to the `%SRCROOT%` base, which the log declares as the repository root (with its `file://` URI when it is known). See [CI](CI).

Findings carry paths relative to the project root (`--cwd`), but GitHub resolves annotation and SARIF paths against the repository root. So `github` and `sarif` prefix each path with the project's directory: `--path-prefix <dir>` when given, otherwise, under GitHub Actions, the project root relative to `GITHUB_WORKSPACE` (no prefix when the project is outside it), otherwise none. In a monorepo job that runs `typedintl check --cwd apps/web`, annotations therefore point at `apps/web/src/...` without extra flags; outside GitHub Actions pass `--path-prefix apps/web`. `pretty` and `json` keep project-relative paths.

## `typedintl explain`

```bash
typedintl explain [--config <file>] [--cwd <dir>] > contract.json
```

Prints the call contract of every message key as JSON, `{ defaultLocale, locales, keys: { key: { params, tags } } }`: the params and tags of the default locale's message (a key only another locale has uses that one). A script reads it instead of parsing the catalogs.

## Build plugins: `@typedintl/cli/vite` and `@typedintl/cli/next`

The build plugins precompile each catalog module's ICU messages at build time, so the ICU parser leaves the bundle, with nothing generated on disk. App code keeps `icuSyntax` from `@typedintl/core/syntax/icu`; remove a plugin and the app still works, with the parser bundled and parsing at runtime. The plugins also resolve namespace imports (`#locales/checkout`), ship each page's words as one JSON file per locale, load the words a route's code reads, and report a bad catalog at its line. See [Precompiling ICU messages](Message-Syntax#precompiling-icu-messages) and [Split namespaces](Split-Namespaces-Reference).

```ts
// Next 15.5+ or 16.4+: export default withTypedintl(config)
import { withTypedintl } from "@typedintl/cli/next";
// Vite 6.4+, 7.3+ or 8.4+: plugins: [typedintl()]
import { typedintl } from "@typedintl/cli/vite";
```

On Node without a bundler, `node --import @typedintl/cli/register src/server.ts` resolves namespaces the same way (Node 22.15 or newer).

Verified with Next 15.5 on webpack, Next 16.5 on webpack and Turbopack, and Vite 6.4, 7.3 and 8.4.

| Option       | Default                                               | Description                                                                                                                                                                                              |
| ------------ | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `root`       | Vite `root` / `process.cwd()`                         | Directory holding `typedintl.config.ts`, like the CLI's `--cwd`. `catalogs` and `exclude` globs are relative to it. For `next build <dir>`, pass `withTypedintl(config, { root: import.meta.dirname })`. |
| `configPath` | `typedintl.config.{ts,mts,json}`, `.typedintlrc.json` | Config file relative to `root`, like the CLI's `--config`. ICU precompilation requires `syntax: "icu"`. Vite can generate namespace hints with any syntax.                                                                       |
| `precompile` | `true` (Vitest: see below)                            | `false` keeps `@typedintl/core/syntax/icu` (with the parser) and only checks ICU syntax in catalogs. `"client"` precompiles the browser build only, for size-capped servers.                                                                                                           |
| `exclude`    | `[]`                                                  | Importer globs (such as `"src/admin/**"`) whose `@typedintl/core/syntax/icu` imports keep the full parser, for code that formats messages that are not in a catalog.                                           |
| `serverWords` | `"auto"` | Vite. Where a server build's words are. `"bundled"`: in the server's code. `"client"`: nowhere in it; the server reads the words files of the client build when a request needs them (through `readWordsWith(...)`, or a Cloudflare Worker's assets binding), and a server build with no client build to read fails. `"auto"`: `"client"` for a build for Cloudflare Workers (an environment that resolves the `workerd` condition, as `@cloudflare/vite-plugin` sets it) whose Wrangler config names a static assets binding, or has no Wrangler config (then `ASSETS`); `"bundled"` for every other server (Node). |
| `clientOutDir` | the client environment's `build.outDir` | Vite. The client build's output folder, for a server built by a separate command (`vite build --ssr --outDir dist/server`). |
| `loaderFunctions` | `[]` | Vite. Functions the app hands a module loader to, by the name its code calls them by (`["createModuleLoader", "React.lazy"]`): an `import("...")` with a literal specifier in their arguments resolves only once the words of the namespaces its module reaches have loaded, as `loadWithWords` does. In the browser and under Vitest; on a server it stays the plain `import()`. A listed call with no `import("...")` in its arguments cannot wait, and the plugin warns of it with its file and line. Anything but a list of names (`name` or `a.b`) throws a `TypeError` when the plugin is set up. |

| Bundler          | Catalog transform                                                                                                                                                                                    | Alias of the exact specifier `@typedintl/core/syntax/icu`                                                                                    |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Vite             | `transform` hook (`enforce: "pre"`) for `.ts`/`.js` catalogs. Client and SSR                                                                      | `resolveId` to `@typedintl/core/syntax/icu/precompiled`, except for importers in `node_modules`, in the `@typedintl/core` package, or in `exclude` |
| Next (webpack)   | `module.rules` pre-loader `@typedintl/cli/next/loader`, server and client                                                      | `resolve.alias["@typedintl/core/syntax/icu$"]`; importers in `node_modules` and `exclude`d importers are rewritten to import the real parser  |
| Next (Turbopack) | Next 16: `turbopack.rules["*"]` with `condition: { all: [{ not: "foreign" }, ...] }`. Next 15 (no `condition`): one rule per catalog glob, keyed `./<glob>` | `turbopack.resolveAlias["@typedintl/core/syntax/icu"]`; `exclude`d importers as with webpack, and on Next 16 dependencies (`foreign`) that import the specifier. On Next 15 `node_modules` importers get the alias |

The plugins compile with the app's own `@typedintl/core` (resolved from `root`), so the IR always matches the runtime that reads it; a `@typedintl/core` without precompiled-ICU support fails the build with a clear message. An invalid ICU message fails the module with `Invalid ICU message at <file>:<line>:<column>` (the Vite dev overlay shows it). A catalog that cannot be read statically produces a warning and keeps the parser for that module only; one that does not parse produces a warning too (its messages are not precompiled). A CommonJS `.cjs` catalog is left untouched: the plugins report it and turn precompilation off, so its messages still format with the parser. A catalog nested deeper than 64 levels (the runtime's limit) fails the build, naming the key and its `file:line:column`. File names and catalog text in warnings and errors have terminal control characters escaped (`\u001B`). Catalogs above `root` (`../` globs) are precompiled while they stay inside the workspace root (the nearest `pnpm-workspace.yaml`, `package.json` with `workspaces`, or `.git`); if a catalog the globs list cannot be precompiled (outside the workspace, a CommonJS `.cjs` module, or not a `.ts`/`.js` module), the plugins warn and turn precompilation off, so its messages still format. `index` barrels matching the `catalogs` globs are precompiled too. A catalog key named `__proto__`, `constructor` or `prototype` fails the build.

**JSON catalogs fail the build**, in every syntax: a JSON catalog where the `catalogs` globs look (as `typedintl check` defines one) stops the build with a message naming the `typedintl migrate` command that converts it, so an app that has not migrated does not build and then fail at runtime. The plugins insert their imports after a hashbang and after `"use client"` or `"use server"`.

In Vite, `precompile: "client"` keeps the server parser while precompiling browser catalogs. Vite also generates [namespace preload hints](Split-Namespaces-Reference#preload-hints), even with `precompile: false`, under any `base` (with a relative `base` or a run-time `experimental.renderBuiltUrl`, `namespacePreloadLinks(set, { code, locale })` hints each file under the URL of the page's own code chunks). A separate SSR build needs `clientOutDir` pointing at the completed client build. On Vite 7 and later, the client is built just before the first server build that reads its files, after other plugins' `buildApp` steps; Vite 6 has no `buildApp` hook, so build the client first there. A server build that read the client build fails when a words file it reads or hints is missing from the client's output, naming the file, its locale and namespaces.

The Vite plugin and `withTypedintl` define `__TYPEDINTL_DEV__` on their dev servers, so the runtime's development checks (such as `strictParams`) also run in the browser there. `TYPEDINTL_DEBUG_ROUTES=1` logs the namespaces each route's `beforeLoad`, `loader`, `head` or React Router loader reads.

Under Vitest (`VITEST` set, or Vite's `mode` is `test`), the Vite plugin still precompiles catalogs but does not alias `@typedintl/core/syntax/icu`, so unit tests that format inline messages (`createTestIntl`) keep the parser. Pass `precompile: true` to alias there too.

`withTypedintl` returns a config function (`(phase, { defaultConfig }) => Promise<NextConfig>`) and accepts a config object or function. It keeps your `webpack()` and `turbopack` settings, and merges rules you already have for the same key into an array. The catalog transforms are internal; without a supported bundler, `icuSyntax` parses each message on first use and formats as fast.

## `typedintl migrate`

```bash
typedintl migrate --from <i18next|next-intl|json> (--out <dir> | --in-place | --dry-run) [options]
typedintl migrate --to namespaces [--workspace] [--dry-run] [options]
```

`--from` converts JSON catalogs into TypeScript namespace modules, in one run, even in a fresh project. It writes only where you say: pass `--out <dir>`, `--in-place` (next to the inputs), or `--dry-run` to preview (without one of them it exits 2).

```bash
typedintl migrate --from i18next --in public/locales --out src/locales --dry-run
typedintl migrate --from json --in locales --in-place
typedintl migrate --from i18next --to icu --in locales --out locales-icu
```

| Option                 | Default                       | Description                                                                                                         |
| ---------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `--from <source>`      | required (not with `--to namespaces`) | `i18next`, `next-intl` or `json`.                                                                           |
| `--to <target>`        | `ts`                          | `ts` writes namespace modules; `icu` writes ICU JSON; `namespaces` moves an app's source to namespace imports (below). |
| `--in <path>`          | `locales/**/*.json`           | A `.json` file or a directory of them.                                                                              |
| `--out <dir>`          | none                          | Output directory. Paths below the input directory are kept: `locales/en/common.json` becomes `<dir>/en/common.ts`.   |
| `--in-place`           | off                           | Write next to the inputs instead. With `--to icu` this rewrites the input JSON. Not combinable with `--out`.        |
| `--force`              | off                           | Overwrite outputs that exist. Without it, a language file (or, with `--to icu --out`, a JSON file) that exists is left as it is, with a warning. |
| `--default-locale <l>` | config `defaultLocale`, `en`  | The locale whose files are `defineMessages` modules; the others are typed against it.                               |
| `--layout <l>`         | `auto`                        | `auto`, `locale-first` (`{lng}/{ns}`) or `namespace-first` (`{ns path}/{lng}`). `auto` counts a folder or file name as a locale when it is in the config's `locales`, or, without them, when it is a language CLDR knows under that exact code, so `ui/en.json` is namespace-first. |
| `--dry-run`            | off                           | Print the planned changes without writing.                                                                          |
| `-c, --config <file>`  | the config lookup             | Config file (`--to namespaces`).                                                                                    |
| `-w, --workspace`      | off                           | Every workspace package with a typedintl config (`--to namespaces`).                                                |
| `--cwd <dir>`          | current directory             | Project root.                                                                                                       |

What it converts from i18next:

- `{{name}}` and the unescaped `{{- name}}` become `{name}`. `{{x, number}}`, `{{d, date}}`, `{{d, time}}` and `{{d, datetime}}` become `{x, number}` / `{d, date}` / `{d, time}` / `{d, date}`; other formats (`currency(EUR)`, `relativetime`, custom formatters) are dropped with a warning. ICU argument names cannot contain `.` or `-`, so `{{user.name}}` becomes `{user_name}`, with a warning listing each rename (pass the new name at call sites).
- Plural groups: `item_one` / `item_other` (and `_zero`, `_two`, `_few`, `_many`) become one message under the base key, `item: "{count, plural, one {...} other {...}}"`. The selector is always `count`, as in i18next. A set becomes a plural only with an `_other` form and at least one other form; ordinary keys that merely end in `_one` or `_two` are kept as they are, with a note.
- Ordinal groups: `place_ordinal_one` / `place_ordinal_other` become `{count, selectordinal, ...}` under `place`.
- Context variants: `friend_male` / `friend_female` next to a plain `friend` become `friend: "{context, select, male {...} female {...} other {...}}"`, with the base message as `other`. Other keys that look like context variants (`greeting_formal` and `greeting_casual` beside `greeting`) stay plain keys, with a note.
- When a plain key already uses the base name, the group is written to `<base>_plural`, `<base>_ordinal` or `<base>_context` instead, with a warning; when that key is taken too, to `<base>_plural_2`, `_3` and so on. A migrated group never replaces an existing key.
- Literal `'`, `{` and `}` (and `#` inside plural branches) are escaped for ICU.
- Nesting (`$t(other.key)`) has no ICU equivalent: it is kept as literal text and reported as a warning.

Every i18next and next-intl result is parsed as ICU; a message that does not parse is reported as a warning. next-intl messages are already ICU and are carried over, as are arrays and nested objects.

A JSON number or boolean is written as its text, and `null` is left out, with a note.

With `--to ts` (the default) each namespace and locale becomes one language file: the default locale's `export default defineMessages({ ... })`, every other locale's `export default { ... } satisfies TranslationOf<typeof ns>`. `locales/{lng}/{ns}.json` becomes `locales/{lng}/{ns}.ts`; in the namespace-first layout (`locales/pages/auth/{lng}.json`) the folders are the namespace (`pages.auth`); a whole-locale file `locales/{lng}.json` becomes `locales/{lng}/<key>.ts` for each top-level object, its top-level messages going to the namespace `common`. Where the config's `catalogs` pattern names a namespace at an output, that one is used; otherwise `migrate` prints the `catalogs` pattern and the `"#locales/*"` `package.json` import to set. Two inputs that would be written to the same file (in any case), namespaces that cannot name a file on Windows, a file whose name or folder names no locale, and no JSON catalog to convert are errors, reported before anything is written. A language file that cannot be read (no permission) is left as it is, with a warning. Every file is written to a temporary file next to it and renamed over its target only once all are written, so a refused or unwritable target writes nothing. Review the warnings, run `typedintl check`, then delete the JSON inputs. See [Migrating](Migrating-to-typedintl).

**`--to namespaces`** edits an app's source once, in place, from string namespaces to namespace imports. Each project's `package.json` gets `"imports": { "#locales/*": ... }` (the `catalogs` pattern at the default locale), and a package whose namespaces another imports gets `"exports": { "./locales/*": ... }`. Language files take their forms (`defineMessages` for the main language, `satisfies TranslationOf<typeof ns>` for the others; JSON catalogs of a `{namespace}` pattern become `.ts` files). `useTranslations("a.b")` becomes `useTranslations(a, "b")` with `import a from "#locales/a"` (likewise `t.scope` of the root translator, `loadNamespace`, `getTranslations`, preload lists, the config's `translationHooks`; `formErrors<...>()` becomes `formErrors(a, "b")`). `defineI18n` loses `messages` and `load` for `load: namespaces()`, and removed config keys, barrels and `splitCatalog` indexes go. What it cannot resolve (dynamic namespaces, `msg()` and `<T id>` keys, unresolved aliases) is reported as `file:line` and left as it is. A second run changes nothing.

## `typedintl export` and `import`

Round-trip a locale's words through translation tools. Nested words are flattened to dotted keys on export, each key below its namespace (`checkout.title`), and nested again on import. The round trip is lossless: a key that itself contains a dot (`"auth.login"` written flat) is exported as `auth\.login`, and exporting a locale and importing the file back leaves the language files byte for byte, in PO, XLIFF and JSON.

```bash
typedintl export --format po --locale fr --out fr.po
typedintl import --in fr.po --locale fr
typedintl export --format xliff --in src/locales/fr/checkout.ts --source src/locales/en/checkout.ts --out checkout.fr.xlf
```

The format is `po`, `xliff` or `json`. Without `--format` it comes from the extension of the file (`.po` or `.pot`, `.xliff` or `.xlf`, `.json`): `--in` for `import`, `--out` for `export`. `export` to stdout writes PO, and `import` asks for `--format` when the extension names none of them.

**`export`** without `--in` reads the project's namespace modules of `--locale`, with the default locale's as the source. A declared locale with no files yet exports the source keys, untranslated. A value it cannot read without running the module (a spread of an import, a call) is left out with a warning. A namespace's key that lies where a deeper namespace is (`payment` in `checkout` beside the namespace `checkout.payment`) stops the export, since an exchange file cannot tell their words apart.

| Export option          | Default                         | Description                                          |
| ---------------------- | ------------------------------- | ---------------------------------------------------- |
| `--in <file>`          | the project's namespace modules | One catalog to export instead: a language file (`.ts`, `.js`) or JSON. |
| `-f, --format`         | from `--out`, else `po`         | `json`, `po` or `xliff`.                             |
| `-l, --locale`         | config `defaultLocale`, `en`    | Locale to export.                                    |
| `--default-locale <l>` | config `defaultLocale`, `en`    | Source locale written into XLIFF.                    |
| `--source <file>`      | the default locale's modules (without `--in`) | Source-language catalog (`.ts`, `.js` or JSON): reference strings (XLIFF `<source>`, a PO `#. source:` comment), and its keys that the catalog lacks are exported untranslated (PO `msgstr ""`, XLIFF `<target state="needs-translation">`). |
| `--out <file>`         | stdout                          | Write to a file.                                     |
| `--cwd <dir>`          | current directory               | Project root.                                        |

**`import --locale <l>`** merges each namespace's words into its language file of that locale, key by key. It replaces the string literals of the keys that changed and adds the missing ones; keys the import lacks (a fuzzy PO entry, say), comments, spreads, constants, quotes and formatting stay. The words take the default locale's shape: a list stays a list and an object keyed `0`, `1` stays an object (a list translated in part is completed from the language file), and flat JSON keys (`"checkout.title"`) go where the default locale nests them. In another locale, keys the default locale lacks are left out with a warning, since the file's `satisfies TranslationOf` would reject them. A key a spread gives is written over the spread's value. A new file goes where the `catalogs` pattern puts it, as `{ ... } satisfies TranslationOf<typeof ns>`. With `--out <file.ts>` only that language file is written; with `--out <file.json>`, or no `--out` and no `--locale`, the words are written (or printed) as JSON. Importing nothing is an error.

| Import option              | Default            | Description                                                                                                          |
| -------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `--in <file>`              | required           | PO, XLIFF or JSON file to import.                                                                                    |
| `-f, --format`             | from `--in`        | `json`, `po` or `xliff`.                                                                                             |
| `-l, --locale <l>`         | none               | Write the language files of this locale. It must be one the config declares.                                         |
| `--out <file>`             | stdout             | A language file (`.ts`, `.js`) or a JSON file to write.                                                              |
| `--flat`                   | off                | Keep flat dotted keys instead of restoring the nesting (JSON output only).                                           |
| `--include-fuzzy`          | off                | Import PO `#, fuzzy` and XLIFF `needs-review-*` entries as translated.                                               |
| `--source-fallback`        | off                | Fill untranslated (and skipped fuzzy) entries with their source text (XLIFF `<source>`, PO `#. source:` comment).    |
| `--base <ref>[:<path>]`    | none               | Import only the keys `--in` changed since this git revision, against the language files (see below). `<path>` names the copy at the revision, from the repository root (needed for an `--in` outside it). |
| `--prune`                  | off                | With `--base`: also remove the keys `--in` held at that revision and lacks now.                                      |
| `--on-conflict <how>`      | `fail`             | With `--base`, a key both sides changed: `fail` (stop, write nothing), `ours` (keep the language files') or `theirs` (take `--in`'s). |
| `--cwd <dir>`              | current directory  | Project root.                                                                                                        |

**The file's language must be the target's.** A file that names its language (PO `Language:`, XLIFF `target-language`) must name the locale written into, `--locale` or that of the `--out` language file; otherwise `import` refuses, naming both. The match ignores case and reads `_` as `-` (`pt_BR` goes into `pt-BR`). A target with no region also takes a region of its language written in its script (a PO `Language: de_DE` or `de_AT` goes into `de`, `zh_CN` into `zh`); another language, another region than the target names, or a script the language is not written in (`zh_TW` or `zh_Hant_TW` into `zh`) is refused.

**Porting a branch with `--base`.** `import --base <ref>` compares three versions: the file now, its copy at that git revision, and the language files. It imports only the keys the branch changed, so text the target changed since stays. A key both sides changed (or the target deleted, or rewrote as another type) is a conflict that stops the import unless `--on-conflict` says which side wins. A list is one value: it is taken whole or not at all, and a list the branch holds with an untranslated item is never taken. When `--in` was not at that revision, every key counts as added, and the import says so. `--prune` also removes the keys the file held at that revision and lacks now, unless the target changed their text since, and never one the file still lists untranslated or fuzzy (a fuzzy or empty PO entry, an XLIFF unit to translate or review, a JSON `null`). It keeps keys the target added below a removed object (with a warning), refuses to remove a key a spread or computed key still supplies, names a removed namespace for you to delete, and reports keys other locales still hold. The first `:` outside a reflog date `@{...}` splits the revision from the path:

```bash
typedintl import --format json \
  --in ../app-feature/locales/en/editor.json --out locales/editor/en.ts \
  --base "$(git merge-base main feature):locales/en/editor.json" --prune
```

`import` refuses input it cannot read or merge, and then writes nothing (exit 2): an XLIFF document whose root is not `<xliff version="1.2">` (XLIFF 2.0 is not supported), a PO line that is not a keyword, quoted string or comment (the error gives the line), a non-empty PO file with no entries, JSON that is not an object, a JSON number or boolean (naming its key), a key written both dotted and nested, keys that are both a message and a parent (`a` and `a.b`; `--flat` keeps both, and an escaped `a\.b` is not a conflict), a locale the config does not declare, a changed key that is not a string literal or that a later spread would override, a language file that does not parse or cannot be read, and a namespace key that lies where a deeper namespace is. Files are written to a temporary file next to each target and renamed only once all are written, so a symlinked, outside-the-root or unwritable target writes nothing. PO plural entries (`msgid_plural`, `msgstr[n]`) are not converted to ICU: they are left out and listed in a warning. `null` counts as untranslated. Only a key named `__proto__` is dropped. On export, XLIFF refuses a key, message or source text with a character XML 1.0 cannot carry (a control character other than tab or a line break, a lone surrogate, U+FFFE, U+FFFF), naming the key; PO and JSON export them. XLIFF keeps a carriage return as `&#13;`.

`import` never turns a gap into a translation. Untranslated entries (PO `msgstr ""`; XLIFF units with no or an empty `<target>`, or the state `new`, `needs-translation`, `needs-adaptation` or `needs-l10n`) and fuzzy entries are left out and listed in a warning, so a missing translation stays visible to `typedintl check` (`missing-key`) and falls back to another locale at runtime instead of showing an empty or source-language string. Opt in with `--include-fuzzy` and `--source-fallback`.

The workflow around these two commands is described in [Working with translators](Organizing-Translations#working-with-translators). PO output is escaped (a newline in a message cannot start a new PO entry), and XLIFF is built and parsed with a real XML library.

## `typedintl gen errors`

```bash
typedintl gen errors --lang <ts|json|go|py> --registry <file> [--out <file>] [--public] [--check] [options]
```

Projects an [error registry](Error-Contract) (schema `typedintl/errors-registry@1`). The registry is validated first; on issues the command prints one `<file>: <path>: <problem>` line per issue, writes nothing and exits 1.

- `--lang json` writes the canonical projection (sorted keys, defaults filled in, transport codes included), for other repositories and languages, or to serve at `/.well-known/errors.registry.json`.
- `--lang ts` turns a JSON registry into `export const apiErrors = defineErrors({ ... } as const)`, a data module with literal types, for projects where another language owns the registry. It contains no switches or per-code functions. It imports `defineErrors` from `@typedintl/core/errors/registry` and is compact: one code per line, and only what the runtime reads. It leaves out defaults (`params: {}`, `retryable: false`, `safeDetails: false`, the `server` origin, the `toast` surface), `since`, `description`, `deprecated`, domain owners, retired reasons and the transport codes `defineErrors` adds itself. A code's `title` stays, so a TypeScript server sends the same problem titles; `--no-titles` drops them (the message then comes from the catalog, or the code). Read a code's defaults with [`errorFacts(registry, code)`](Errors-Reference#isknowncoderegistry-code-errorfactsregistry-code), which gives them back. For a registry of about 1,100 codes the module is about 70% smaller than the JSON form (96 KB against 316 KB, 65 KB with `--no-titles`). The other languages keep every field, and so does any output generated from a compact module used as `--registry`, minus the fields it left out.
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
| `--no-titles`       | off                       | Leave each code's `title` out of the module (`--lang ts` only).                                   |
| `--package <name>`  | `apierrors`               | Go package name (`--lang go`).                                                                    |
| `--export <name>`   | the first registry export | Export to read from a module registry.                                                            |
| `--cwd <dir>`       | current directory         | Project root.                                                                                     |

```bash
typedintl gen errors --lang json --public --registry src/contract/errors.ts --out public/errors.registry.json
typedintl gen errors --lang ts --registry errors.registry.json --out src/errors.registry.ts
typedintl gen errors --lang ts --no-titles --registry errors.registry.json --out src/errors.registry.ts
typedintl gen errors --lang go --package apierrors --registry errors.registry.json --out internal/apierrors/errors_gen.go
typedintl gen errors --lang py --registry errors.registry.json --out app/api_errors.py
typedintl gen errors --lang go --registry errors.registry.json --out internal/apierrors/errors_gen.go --check
```

## `typedintl contract`

```bash
typedintl contract pull [--from <src>] [--from-format <f>] [--out <file>] [--lock <file>] [--gen <lang>:<file>[,options]] [--keep-source <file>] [--contract-version <semver|derived>] [--frozen] [--expect-sha256 <hex>]
typedintl contract check [--out <file>] [--lock <file>] [--against <src>] [--from-format <f>] [--format <format>] [--path-prefix <dir>]
typedintl contract diff <old> <new> [--from-format <f>] [--require-bump] [--format <format>]
```

Keeps a copy of another repository's [error registry](Error-Contract#sharing-the-contract) in sync. A source (`--from`, `--against`, and the two `diff` arguments) is one of:

- a path: a `.json` registry is copied byte for byte; a module registry (`.ts`, `.mts`, `.js`, `.mjs`) is written as its canonical projection. Paths resolve inside the workspace root unless `--allow-outside-root` is given.
- an `https://` URL, for example a backend's `/.well-known/errors.registry.json`. Redirects are followed only to `https`, the body is limited to 10 MB, a request times out after 30 seconds, and URLs with credentials are refused (they would end up in the lock).
- `git+https://<host>/<repo>.git#<path>` or `#<ref>:<path>` (a branch, a tag, or a full 40- or 64-digit commit SHA). The file is read from a shallow, sparse clone into a temporary directory, so `git` must be on the `PATH`; private repositories use your git credential helper. The lock records the commit the source resolved to (`commit`), for branches and tags too. An https remote keeps its port.
- a local checkout, `<repo path>#<ref>:<path>` (ref default `HEAD`), read as committed at the ref with git, never from the working tree. A checkout outside the workspace root needs `--allow-outside-root`. The lock records the commit and, when the checkout's `origin` is reachable over https (an ssh `origin` on the same host and path counts), that remote at the resolved commit (`git+https://host/org/api.git#<commit>:<path>`) instead of the path. A path with a `#` is read as a file unless the part before the `#` is a git checkout.

A source may also be a `code-list-v3` registry: a numeric schema `"version": 3` whose codes are a list of `{ code, ... }` objects (often named `registry.public.json`). `--from-format` sets the format of `--from`, `--against` and the `diff` inputs: `auto` (the default) converts a source whose numeric `"version"` is `3` the way [`import-registry --from code-list-v3`](#typedintl-import-registry) does, `code-list-v3` requires one, and `typedintl` reads the source as a canonical registry. The conversion's warnings are printed, and the vendored file is the converted canonical registry.

**`pull`** reads the source, validates it (nothing is written when it has issues; exit 1), writes it to `--out`, generates every `--gen` target from it (`ts:<file>` runs `gen errors --lang ts`, `ts:<file>,no-titles` the same with `--no-titles` (the lock records it, so `contract check` regenerates the file the same way), `json:<file>` `--lang json`, `go:<file>[,package=<name>]` `--lang go --out <file>` with the package name (default `apierrors`), `py:<file>` `--lang py`) and writes the lock. Without `--from`, it pulls again from the lock's `source`, which may be a `.ts`/`.js` registry module that the CLI imports and runs: treat the lock file as trusted, like the config, and review changes to it as code. It reports the number of codes it wrote (`Pulled shop-api@1.0.0 (1 code) …`).

- `--frozen` (for CI) pulls exactly what the lock records: it refuses a git source that resolves to another commit (a branch or tag that moved; pin the commit with `#<sha>:<path>`), a source whose bytes differ from `sourceSha256` (even when it converts to the same registry), and a vendored file that would differ from `fileSha256`. `--expect-sha256 <hex>` refuses a registry whose contract hash is not `<hex>`. A refused pull writes nothing.
- `--keep-source <file>` also vendors the source file byte for byte; the lock records it as `sourceFile`, and `contract check` holds it to `sourceSha256`.
- `--contract-version <semver>` sets the version of a converted code list, and the lock keeps it (`contractVersion`), so later pulls, `--frozen` included, and `contract check` read the source at that version again. `--contract-version derived` drops it. Without it, and without `contractVersion` in the source, the version is derived: the vendored copy's version raised by the class of the changes since (`1.0.0` on the first pull); without a vendored copy, from the lock (kept when its hashes match, a patch bump when only the file changed, a major bump with a warning when the contract changed). A derived version is marked in the vendored file (`extensions["x-code-list"].versionDerived`) and hashed as `1.0.0`, so the same source gives the same contract hash on every machine.

**`errors.registry.lock.json`**

```json
{
  "source": "git+https://github.com/acme/api.git#contract/errors.registry.json",
  "name": "shop-api",
  "version": "1.3.0",
  "commit": "4e1d…",
  "sourceSha256": "b07a…",
  "sha256": "9f2c…",
  "fileSha256": "71c3…",
  "targets": [{ "lang": "ts", "out": "src/errors.registry.ts", "titles": false }],
  "generated": { "src/errors.registry.ts": "sha256:4b1a…" }
}
```

A lock pulled from a converted `code-list-v3` source also records `"sourceFormat": "code-list-v3"`. A `ts` target pulled with `,no-titles` records `"titles": false`, as above.

`sha256` is the contract hash (`registryHash`): the canonical JSON of the registry (sorted keys, defaults filled in) without documentation: `title`, `description` (at every depth), domain `owner` and `extensions`. Generated Go, Python and TypeScript headers and `--expect-sha256` use the same hash. `sourceSha256` is the SHA-256 of the source file as fetched and `fileSha256` that of the vendored file, both with line endings normalized (for an LF file, the digest `sha256sum` prints); `commit` is the commit a git source resolved to. `targets` records each `--gen` target (`lang`, `out`, Go `package`). `generated` holds the SHA-256 of each generated file, including the Go runtime files (`problem.go`, `problem_strict.go`, `problem_release.go`) written next to a `go:` target.

Every write (here and in every other command) goes to a temporary file that is renamed over the target. A target that is a symlink, or that resolves outside the workspace root through a symlinked directory, is refused before anything is written.

**`check`** exits 1 when the vendored registry is missing or invalid, differs from the lock's `fileSha256` by any byte (hand edits to titles and `extensions` included), the lock has no `fileSha256` (run `typedintl contract pull --frozen` once to record it), a `--keep-source` file differs from `sourceSha256`, its hash or `name@version` differs from the lock, a file one of the lock's `targets` generates (runtime files included) is missing, stale (regenerating the target from the vendored registry gives different output) or edited, the lock's `generated` list leaves out a file the targets produce or lists one they do not, or the source would vendor a different file (contract, documentation and extension changes, order or formatting); the changes are then listed with their class. The source is `--against <src>` or, when that is omitted, the lock's `source` if it is a local path that exists. A URL or `git+https` source is never fetched implicitly: pass it with `--against` to compare with it.

**`diff`** classifies every change from `<old>` to `<new>` as `patch`, `minor`, `major` or `forbidden` (the [compatibility table](Error-Contract#versioning)), extensions field by field (`extensions.x-code-list.legacyNumericCodes.team.denied: changed from [3000] to [3002]`). Changes to client-side context params are listed as `client` changes, outside the bump check. It exits 1 on a forbidden change and, with `--require-bump`, when `<new>`'s `version` bump is smaller than the strictest change (for two code lists without `contractVersion`, on any change, naming the bump it needs). Before 1.0.0, a minor bump covers major changes and a patch bump covers minor ones.

A converted code list lists only the codes the source defines, without the transport codes typedintl merges into every registry it reads, and keeps the source's order of enum values. A code-list field typedintl has no equivalent for is kept in `extensions["x-code-list"].fields`, with one warning that counts the codes. A legacy number mapped to two codes is an issue the conversion, `pull`, `check` and `diff` reject.

| Option                | Default                     | Description                                                                                                       |
| --------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `--from <src>`        | the lock's `source`         | Source to pull (`pull`).                                                                                          |
| `--keep-source <file>` | none                       | Also vendor the source file byte for byte (`pull`).                                                               |
| `--contract-version <v>` | from the source, else derived | Version of a converted code list, kept in the lock; `derived` drops it (`pull`).                             |
| `--frozen`            | off                         | Refuse a source whose commit or hashes differ from the lock's (`pull`).                                           |
| `--expect-sha256 <hex>` | none                      | Refuse a registry whose contract hash is not `<hex>` (`pull`).                                                    |
| `--out <file>`        | `errors.registry.json`      | Vendored registry (`pull`, `check`).                                                                              |
| `--lock <file>`       | `errors.registry.lock.json` | Lock file (`pull`, `check`).                                                                                      |
| `--gen <lang>:<file>` | none                        | Generate `ts` (`ts:<file>,no-titles` drops the titles), `json`, `go` (`go:<file>,package=<name>`) or `py` from the vendored registry; repeatable (`pull`). |
| `--against <src>`     | the lock's local `source`   | Compare the vendored registry with a source (`check`). URLs are only fetched when passed here.                    |
| `--from-format <f>`   | `auto`                      | `auto`, `typedintl` or `code-list-v3`: the format of `--from`, `--against` and the `diff` inputs.                |
| `--require-bump`      | off                         | Enforce the version bump (`diff`).                                                                                |
| `-f, --format <f>`    | `pretty`                    | `pretty`, `json` or `github` (workflow annotations).                                                              |
| `--path-prefix <dir>` | from `GITHUB_WORKSPACE`, else none | Prefix `github` paths with the project root relative to the repository root (`check`).                       |
| `--cwd <dir>`         | current directory           | Project root.                                                                                                     |

Each subcommand accepts only its own options: `contract check --gen` fails with `Option "--gen" does not apply to "contract check"`. `typedintl contract --help` lists each subcommand's options.

```bash
typedintl contract pull --from https://api.example.com/.well-known/errors.registry.json --gen ts:src/errors.registry.ts
typedintl contract pull --from ../api/errors.registry.json --gen go:internal/apierrors/errors_gen.go,package=apierrors
typedintl contract check --format github
typedintl contract check --against https://api.example.com/.well-known/errors.registry.json
typedintl contract pull --from git+https://github.com/acme/api.git#contracts/registry.public.json --from-format code-list-v3
typedintl contract pull --from ../api#main:contracts/registry.public.json --keep-source vendor/registry.public.json
typedintl contract pull --frozen
git show origin/main:errors.registry.json > base.registry.json
typedintl contract diff base.registry.json errors.registry.json --require-bump
```

## `typedintl import-registry`

```bash
typedintl import-registry --from <code-list-v3|typedintl> <file> [--out <file>] [--name <name>] [--contract-version <v>]
```

Converts a registry to the canonical `typedintl/errors-registry@1` JSON and validates it; on issues it prints them, writes nothing and exits 1. `--from typedintl` normalizes a typedintl registry (JSON or module). `--from code-list-v3` maps a schema v3 registry whose codes are a list of `{ code, ... }` objects, see [Adopting a code-list v3 registry](Error-Contract#adopting-a-code-list-v3-registry). `contract pull`, `check` and `diff` read such registries directly too (`--from-format`).

What a `code-list-v3` registry has that typedintl has no field for goes to `extensions["x-code-list"]`, keyed by code: legacy numeric codes, `detail`, original origins (`origin: "auth"` becomes `server`) and unknown fields. A param type with no typedintl equivalent (`uuid`, …) is imported as `string`, with the original type in `extensions["x-code-list"].paramTypes[code][param]`. A duplicate code keeps its first definition, with a warning. The result lists only the codes the source defines (no transport codes), also with `--from typedintl`.

| Option                   | Default                                                        | Description                                                                                                         |
| ------------------------ | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `--from <format>`        | required                                                       | `code-list-v3` or `typedintl`.                                                                                      |
| `--out <file>`           | `errors.registry.json`                                         | Output file.                                                                                                        |
| `--name <name>`          | the registry's `name` field, else `errors`                     | Contract `name`.                                                                                                    |
| `--contract-version <v>` | the registry's `contractVersion`, else `registryVersion`, else `1.0.0` | Contract `version`. A code-list registry's `"version": 3` is its schema version, so without either field every import is `1.0.0` (with a warning) and `contract diff --require-bump` cannot see a bump: pass it. |
| `--cwd <dir>`            | current directory                                              | Project root.                                                                                                       |

## Programmatic use

The `@typedintl/cli` root exports the functions behind the commands (`checkProject`, `checkWorkspace`, `migrateCatalogs`, `exportCatalog`, `importCatalog`, `generateErrors`, `pullContract`, `checkContract`, `diffRegistries`, `importRegistry`), `runCli`, `formatDiagnostics`, `loadCliConfig`, `parseCliConfig`, `createMemorySourceProvider` / `createDiskSourceProvider`, `CHECK_RULE_IDS`, `TYPEDINTL_CLI_VERSION` and their types (`SourceProvider`, `CheckResult`, `Diagnostic`, `CheckRuleId`, …, and the custom-rule types `CustomCheckRule`, `CheckMessage`, `CheckFinding`), which makes it possible to run the checker against an in-memory file set in tests. The scanner, catalog transforms, single formatters and other internals are not exported, and neither is `@typedintl/core/internal`, which the CLI uses and which may change in any release. The binary and the build plugins are the supported interface.

Three readers serve your own reports and scripts:

- `loadCatalogs({ cwd, workspace })` reads a project's catalogs, or every package's in a workspace (from `sources` too), as one message per key and locale, the default locale's first, with its file and position.
- `readIcu(message)` returns an ICU message's arguments (with their formatting), params, tags and visible text.
- `readCatalogFile(file, source?)` reads one catalog file synchronously without running it, the way `typedintl check` does, inside a typedintl project or not. It returns the file's `words` (plain objects, lists and strings) and its `messages`, every string by dotted key; a `.json` file is read as JSON. It throws a `SyntaxError` naming the file and position when the file does not parse, exports no object, holds a value only running it gives or something that is not words (a function, a class, a number, a boolean, `null`), has a key named `__proto__`, `constructor` or `prototype`, or nests deeper than the runtime reads.

```ts
import { loadCatalogs, readIcu } from "@typedintl/cli";

const { messages } = await loadCatalogs({ workspace: true });
for (const entry of messages) {
  const { args } = readIcu(entry.message);
  if (args.some((arg) => arg.kind === "date" && arg.style === undefined)) {
    console.log(`${entry.file}:${entry.line} ${entry.key} (${entry.locale})`);
  }
}
```
