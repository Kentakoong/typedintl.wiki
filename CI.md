Run `typedintl check` on every pull request so that a missing translation, an unused key or a broken ICU message fails the build before it ships. You can use the GitHub Action, or call the CLI yourself.

## The GitHub Action

[`Kentakoong/typedintl-action`](https://github.com/Kentakoong/typedintl-action) runs `typedintl check` and reports every finding as an inline pull request annotation, writes a job summary, sets outputs and can write a SARIF report for code scanning.

```yaml
name: i18n
on:
  pull_request:

permissions:
  contents: read

jobs:
  typedintl:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version-file: package.json
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - uses: Kentakoong/typedintl-action@v1 # or pin a commit SHA
        with:
          fail-on-warnings: "true"
```

`v1` is tagged once `@typedintl/cli` is published to npm. The action's README has the full reference: [inputs](https://github.com/Kentakoong/typedintl-action#inputs) (`working-directory`, `config`, `format`, `sarif-file`, `fail-on-warnings`, `args`, `version`) and [outputs](https://github.com/Kentakoong/typedintl-action#outputs) (`cli-version`, `exit-code`, `error-count`, `warning-count`, `sarif-file`).

### Which CLI version runs

The action never runs an unpinned `latest`:

1. The CLI installed in your project: `node_modules/.bin/typedintl` in `working-directory` or a parent directory up to the repository root (hoisted workspace installs included).
2. Otherwise `npx --yes @typedintl/cli@<version>`, with the version from the `version` input, then your lockfile (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock`), then the range in `package.json`.
3. Otherwise the step fails and asks you to add `@typedintl/cli` as a devDependency.

Install `@typedintl/cli` (and `@typedintl/core`, its peer dependency of the same version) so that CI runs the version your lockfile pins. Both packages release together at one version; a CLI paired with another version of core fails at install, as your package manager reports the unmet peer dependency.

### Extra arguments

`args` takes one argument per line. Lines are never split on spaces or evaluated by a shell, so a value can contain spaces.

```yaml
- uses: Kentakoong/typedintl-action@v1
  with:
    working-directory: packages/web
    config: typedintl.config.json
    args: |
      --allow-empty
      --default-locale
      en
```

### No files matched

`check` exits 1 when the `include` patterns match no source files. In a monorepo, make sure `working-directory` points at the package that holds both your catalogs and your sources, or pass `--allow-empty` in `args` for a package that only holds catalogs.

## Code scanning with SARIF

SARIF results show up in the repository's Security tab and as pull request annotations through GitHub code scanning. Set `sarif-file`, let the step continue on failure so that the upload still runs, and fail the job afterwards. The action rewrites SARIF paths relative to the repository root, so this also works for a package in a monorepo.

```yaml
name: i18n
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  security-events: write # required by upload-sarif

jobs:
  typedintl:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version-file: package.json
          cache: pnpm
      - run: pnpm install --frozen-lockfile

      - id: typedintl
        uses: Kentakoong/typedintl-action@v1
        continue-on-error: true
        with:
          format: pretty # code scanning shows the findings; skip duplicate annotations
          sarif-file: typedintl.sarif

      - uses: github/codeql-action/upload-sarif@v4
        if: always() && steps.typedintl.outputs.sarif-file != ''
        with:
          sarif_file: ${{ steps.typedintl.outputs.sarif-file }}
          category: typedintl

      - name: Fail if typedintl found problems
        if: steps.typedintl.outcome == 'failure'
        run: exit 1
```

Notes:

- Exit codes pass through to the `exit-code` output: 0 clean, 1 findings (or no files matched), 2 usage or config error. On exit code 2 no SARIF is written.
- SARIF levels map from severities: `error` to `error`, `warning` to `warning`, `info` to `note`.
- Every result has a location. Project-level findings such as `no-files` point at the config file (or `package.json` when there is none).
- Each rule carries a short description and a help link to the [rules table](CLI-Reference#rules).
- Pin third-party actions (including this one and `github/codeql-action/upload-sarif`) to a commit SHA in production workflows.

To produce SARIF without the action, redirect the CLI's output: `pnpm exec typedintl check --format sarif > typedintl.sarif`. Result paths are relative to the repository root (the log's `%SRCROOT%`): under GitHub Actions the CLI prefixes them with the project's directory relative to `GITHUB_WORKSPACE`, so `typedintl check --cwd apps/web` reports `apps/web/src/...`. Elsewhere, or to override it, pass `--path-prefix apps/web`. The same prefix applies to `--format github`. See [Output formats](CLI-Reference#output-formats).

## Run the CLI directly

Without the action, `--format github` prints GitHub workflow commands, which GitHub turns into the same pull request annotations:

```yaml
- run: pnpm exec typedintl check --format github
```

In a monorepo, run it for the package with `--cwd packages/web` (or a `working-directory`): annotation paths get the package's directory in front automatically, from `GITHUB_WORKSPACE`. Add `--fail-on-warnings` to fail on warnings too. The same check works as a package script that engineers also run locally:

```json
{
  "scripts": {
    "i18n:check": "typedintl check --fail-on-warnings"
  }
}
```

Keys built from variables (`` t(`status.${status}`) ``) are checked through their TypeScript types, with the project's own `typescript` and `tsconfig.json`. Install `typescript` in the CI job as you do locally: when the types cannot be read, `check` resolves those keys by their syntax alone and reports `key-types-unread`, a warning that fails `--fail-on-warnings` and `--strict`. See [Keys built from variables](CLI-Reference#keys-built-from-variables).

To keep the report as a build artifact, add `--report-file typedintl.txt`: it writes the report as printed (same `--format`, no colors), whether the check passes or fails.

### Git hooks and task caches

`--files` reports, and fails on, only the findings in the files you name, while the whole project is still read, so a pre-commit hook stays relevant to the change:

```bash
pnpm exec typedintl check --files $(git diff --cached --name-only --diff-filter=ACMR)
```

A catalog also reports its namespace's files in the other languages and the sources that read it, and a source file the catalogs of the namespaces it reads. A package that holds only copy can run `typedintl check --catalogs-only`, which scans no source file.

For a task runner's cache, `typedintl check --print-inputs` prints the globs the check reads (configs and their bases, catalogs, sources, the tsconfig files key types read, registries and the `customRules` module), and `--print-inputs=turbo` prints them as the entries of a `turbo.json` task's `inputs`. An unchanged check is then replayed from the cache. See [Git hooks, task caches and reports](CLI-Reference#git-hooks-task-caches-and-reports).

### Keep the error contract in sync

If you generate code from an [error registry](Error-Contract), check it the same way. `gen errors --check` fails when a committed output (and, for Go, a runtime file next to it) differs from what the registry generates; `contract check` fails when a vendored registry drifted from its lock or its generated files went stale:

```yaml
- run: pnpm exec typedintl gen errors --lang go --registry errors.registry.json --out internal/apierrors/errors_gen.go --check
- run: pnpm exec typedintl contract check --format github
```

`contract check` fails when the vendored registry differs from the lock's `fileSha256` by any byte, so a hand edit to a title or an extension fails too; a lock without `fileSha256` fails until you run `typedintl contract pull --frozen` once to record it. A job that pulls the registry itself pins it with `contract pull --frozen`, which refuses a git source that resolved to another commit and a source or vendored file whose hash differs from the lock, or with `--expect-sha256 <hex>`. See [`typedintl contract`](CLI-Reference#typedintl-contract).

## Pull requests that import translations

When a TMS integration or a translator opens a pull request with imported translations (`typedintl import`), the same job protects you: a missing key, a dropped placeholder or a missing plural category fails the build. `import` leaves untranslated and fuzzy entries out of the language files by default, so they show up here as `missing-key` instead of passing as empty or source-language strings. See [Working with translators](Organizing-Translations#working-with-translators).

## Recommended setup

1. Commit a `typedintl.config.ts` or `typedintl.config.json` so CI and local runs agree (their defaults differ; a JSON config rejects unknown keys). See [CLI](CLI-Reference#configuration).
2. Add `@typedintl/cli` to `devDependencies` (next to `@typedintl/core`, its peer dependency).
3. Write every other language's file as `satisfies TranslationOf<typeof ns>` (or type in-code catalogs with `LocaleShape`) so the compiler already catches missing keys (see [Organizing translations](Organizing-Translations#one-folder-per-locale-one-module-per-namespace)), and let `typedintl check` catch what types cannot: unused keys, placeholder mismatches, plural categories, empty messages and hardcoded text.
4. Start with `warning` severities, fix the backlog, then turn on `--fail-on-warnings`.
