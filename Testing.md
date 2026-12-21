typedintl is designed so that most mistakes never reach a test: a wrong key or param fails `tsc`. What is left to test is behavior that depends on data: that a translation exists in every locale, that a plural renders the right text, that a component shows the right string for the active locale. This guide covers unit tests, component tests, missing-key assertions, snapshots and the CLI in CI. The examples use Vitest; they work the same under Jest or `node:test`.

## `createTestIntl`

`createTestIntl` takes the same options as `createIntl`, with defaults for everything, records every missing-translation event in `intl.missing`, and throws on a bad param (`strictParams: "throw"`).

```ts
import { createTestIntl } from "@typedintl/core/testing";
import { expect, it } from "vitest";

it("greets by name", () => {
  const intl = createTestIntl({
    locales: { en: { hi: "Hi {name}" } as const },
  });

  expect(intl.t("hi", { name: "Ada" })).toBe("Hi Ada");
  expect(intl.missing).toEqual([]);
});
```

- With no options you get `{ en: {} }`, a quick way to test code that only needs an instance.
- The first key of `locales` is the default locale unless you pass `defaultLocale`.
- Your own `onMissing` still runs: the recorded events are in addition, not instead.
- Syntax, `fallbackLocale`, `load` and `missing` work as in `createIntl`, so test with the syntax you ship (`syntax: icuSyntax`).
- A param TypeScript cannot vouch for (a missing one, `null`, a string for a `plural`, an object where text goes) throws a `TypeError` naming the key, the param and what it needs, so the test fails. Pass `strictParams: "warn"` or `false` for a test that passes a bad param on purpose.
- `strict` makes `intl.verify()` throw a `MissError` for the misses that must not happen (see [Failing a test on a miss](#failing-a-test-on-a-miss)).

```typescript
function createTestIntl(options?: TestIntlOptions): IntlInstance<...> & {
  readonly missing: MissingTranslationEvent[];
  readonly verify: () => void;
};
```

| Option                                        | Default                             | Description                                |
| --------------------------------------------- | ----------------------------------- | ------------------------------------------ |
| `locales`                                     | `{ en: {} }`                        | Catalogs.                                  |
| `defaultLocale`                               | first key of `locales`, else `"en"` | Initial locale.                            |
| `fallbackLocale`, `syntax`, `load`, `missing` | as `createIntl`                     | See [`createIntl`](Core-Reference#createintloptions). |
| `onMissing`                                   | none                                | Called in addition to recording the event. |
| `strictParams`                                | `"throw"`                           | `"throw"`, `"warn"` (warn once per message, as an app does outside production) or `false`. |
| `strict`                                      | `false`                             | The misses `verify()` rejects: `true` for a read before its namespace loaded (`"not-loaded"`), or a list of kinds (`["missing", "not-loaded"]`). |

Prefer testing against your real catalogs over inline fixtures, because that also tests the catalogs:

```ts
import { createTestIntl } from "@typedintl/core/testing";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { expect, it } from "vitest";

const en = {
  cart: { items: "{count, plural, =0 {Empty} one {# item} other {# items}}" },
} as const;
const pl = {
  cart: {
    items:
      "{count, plural, one {# produkt} few {# produkty} many {# produktów} other {# produktu}}",
  },
};

it.each([
  [0, "Empty"],
  [1, "1 item"],
  [3, "3 items"],
])("renders %i items in English", (count, text) => {
  const intl = createTestIntl({ locales: { en, pl }, syntax: icuSyntax });
  expect(intl.t("cart.items", { count })).toBe(text);
});

it("renders Polish plural categories", async () => {
  const intl = createTestIntl({ locales: { en, pl }, syntax: icuSyntax });
  await intl.setLocale("pl");
  expect(intl.t("cart.items", { count: 2 })).toBe("2 produkty");
  expect(intl.t("cart.items", { count: 5 })).toBe("5 produktów");
});
```

## Asserting that nothing is missing

A missing key does not throw: `t()` returns the key (outside production) and reports the event. In tests that is easy to miss, so make it loud. Two patterns:

**Assert on `intl.missing`** after the code under test ran:

```ts
import { createTestIntl } from "@typedintl/core/testing";
import { expect, it } from "vitest";

const en = { greeting: "Hello" } as const;

it("reports a lookup that no locale can serve", () => {
  const intl = createTestIntl({ locales: { en } });

  // @ts-expect-error the key does not exist; this is what a stale JS caller would do
  intl.t("greetting");

  expect(intl.missing).toEqual([{ locale: "en", key: "greetting" }]);
});
```

Events carry `locale`, `key`, and, when relevant, `fallbackLocale` (served from a fallback), `reason: "format-error"` (a malformed message), `reason: "missing-params"` with the `param` that was not passed, `reason: "invalid-param"` with the `param` and what it `expected` (a value of the wrong kind, under `strictParams: "warn"` or `false`), or, with [split namespaces](Split-Namespaces-Reference), `reason: "not-loaded"` and `namespace` (the namespace had not loaded yet).

**Assert with the miss helpers** instead of matching warning text: `expectNoMisses(source, match?)` throws, listing each miss, when a miss was recorded, and `expectMiss(source, match)` throws unless one was (it returns the matching events). `source` is a `createTestIntl` instance, a recorder or a list of events; `match` picks misses by `kind`, `key`, `keyPrefix`, `locale`, `namespace` and `param`. The kind is `"missing"` (no locale had the key), `"fallback"` (another locale supplied it), `"not-loaded"`, `"missing-params"`, `"invalid-param"` or `"format-error"`.

```ts
import { createTestIntl, expectMiss, expectNoMisses } from "@typedintl/core/testing";
import { it } from "vitest";

const en = { greeting: "Hello", farewell: "Bye" } as const;
const fr = { greeting: "Bonjour" };

it("serves French, falling back for farewell", async () => {
  const intl = createTestIntl({ locales: { en, fr }, fallbackLocale: "en" });
  await intl.setLocale("fr");
  intl.t("greeting");
  intl.t("farewell");

  expectNoMisses(intl, { kind: ["missing", "not-loaded"] });
  expectMiss(intl, { key: "farewell", kind: "fallback", locale: "fr" });
});
```

### Failing a test on a miss

`t()` never throws because of `onMissing`: an error it throws is logged once with `console.error` and `t()` returns what it would have. So a test fails on a miss after the reads, with `verify()`. `createMissRecorder({ strict })` records the misses of any instance (pass its `onMissing` to `createIntl` or `defineI18n`), and `verify()` throws a `MissError` (with the first offending `event`, its `kind` and the `count`) when a miss of a `strict` kind was recorded. `strict: true` rejects reads before their namespace loaded (`"not-loaded"`, a test that passes only because the key rendered); a list names other kinds. `createTestIntl({ strict })` has the same `verify()`.

```ts
import { createIntl } from "@typedintl/core";
import { createMissRecorder } from "@typedintl/core/testing";
import { afterEach, expect, it } from "vitest";

const misses = createMissRecorder({ strict: ["missing", "not-loaded"] });
afterEach(() => {
  try {
    misses.verify();
  } finally {
    misses.clear();
  }
});

const en = { greeting: "Hello" } as const;

it("greets", () => {
  const intl = createIntl({ defaultLocale: "en", locales: { en }, onMissing: misses.onMissing });
  expect(intl.t("greeting")).toBe("Hello");
});
```

`misses.events` holds every miss so far, and `misses.of(match)` the ones `match` picks out.

To make a missing key visible in rendered output instead, use `missing`: `missing: ({ key }) => \`⚠${key}⚠\`` shows exactly which string is untranslated in a screenshot or snapshot.

## Testing every locale

Parity between locales is already a compile-time check (`satisfies TranslationOf<typeof ns>`, or `LocaleShape` for in-code catalogs) and a CLI check (`missing-key`), so a test for it is rarely needed. A useful runtime test is that every locale **renders** a representative message without errors, because ICU syntax errors in a translation are only discovered when formatted:

```ts
import { createTestIntl } from "@typedintl/core/testing";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { expect, it } from "vitest";

const locales = {
  en: { inbox: "{count, plural, one {# message} other {# messages}}" },
  fr: {
    inbox:
      "{count, plural, one {# message} many {# messages} other {# messages}}",
  },
} as const;

it.each(Object.keys(locales) as (keyof typeof locales)[])(
  "%s formats without errors",
  async (locale) => {
    const intl = createTestIntl({ locales, syntax: icuSyntax });
    await intl.setLocale(locale);
    intl.t("inbox", { count: 1 });
    intl.t("inbox", { count: 2 });
    expect(intl.missing).toEqual([]); // a "format-error" event would show up here
  },
);
```

`typedintl check` catches the same malformed messages statically (`icu-syntax`), so use whichever fits your pipeline.

## Testing React components

Render the component inside an `IntlProvider` that holds a test instance. `renderToStaticMarkup` needs no extra dependency:

```tsx
import { renderToStaticMarkup } from "react-dom/server";
import { createIntl } from "@typedintl/core";
import { createTestIntl } from "@typedintl/core/testing";
import { IntlProvider, createReactIntl } from "@typedintl/core/providers/react";
import { expect, it } from "vitest";

const en = { cart: { title: "Your cart", count: "{n} items" } } as const;

// In your app these come from one shared module (or from `Register`); here the bound hooks
// only supply the types. At runtime they read whichever instance the provider holds.
const { useTranslations } = createReactIntl(
  createIntl({ defaultLocale: "en", locales: { en } }),
);

function Cart({ count }: { count: number }) {
  const t = useTranslations("cart");
  return (
    <section>
      <h2>{t("title")}</h2>
      <p>{t("count", { n: count })}</p>
    </section>
  );
}

it("renders the cart", () => {
  const intl = createTestIntl({ locales: { en } });
  const html = renderToStaticMarkup(
    <IntlProvider intl={intl}>
      <Cart count={3} />
    </IntlProvider>,
  );
  expect(html).toBe("<section><h2>Your cart</h2><p>3 items</p></section>");
  expect(intl.missing).toEqual([]);
});
```

With React Testing Library the idea is the same; wrap with a custom `render`:

```jsx
import { render } from "@testing-library/react";
import { createTestIntl } from "@typedintl/core/testing";
import { IntlProvider } from "@typedintl/core/providers/react";
import { en } from "../src/i18n/catalogs";

export function renderWithIntl(ui, { locale = "en" } = {}) {
  const intl = createTestIntl({ locales: { en }, defaultLocale: locale });
  return { intl, ...render(<IntlProvider intl={intl}>{ui}</IntlProvider>) };
}
```

Then `const { intl } = renderWithIntl(<Cart />)`, query by the translated text (`screen.getByText("Your cart")`) and finish with `expect(intl.missing).toEqual([])`. Querying by the visible text keeps the test honest about what users see; reading `en.cart.title` in the assertion keeps it from breaking when copy changes.

Switching the locale in a test is `await act(() => intl.setLocale("fr"))`: the provider subscribes to the instance, so the tree re-renders.

### Components that use `useNow`

Pass a fixed `now` so relative times do not depend on the clock:

```tsx
import { renderToStaticMarkup } from "react-dom/server";
import { createTestIntl } from "@typedintl/core/testing";
import { createIntlFormatters } from "@typedintl/core/intl";
import { IntlProvider, useNow } from "@typedintl/core/providers/react";
import { expect, it } from "vitest";

function Age({ since }: { since: Date }) {
  const now = useNow();
  return (
    <span>
      {createIntlFormatters({ locale: "en-US", now }).relativeTime(since)}
    </span>
  );
}

it("is deterministic", () => {
  const intl = createTestIntl();
  const html = renderToStaticMarkup(
    <IntlProvider intl={intl} now={new Date("2026-06-01T12:00:00Z")}>
      <Age since={new Date("2026-05-29T12:00:00Z")} />
    </IntlProvider>,
  );
  expect(html).toBe("<span>3 days ago</span>");
});
```

## Apps with namespaces

An app built with `defineI18n({ locales, load: namespaces() })` loads each namespace's words on demand, so a test that reads words outside a component, or renders before they load, sees keys. Three helpers from `@typedintl/core/testing` cover it:

- `preloadAll(i18n, modules, { locales? })` loads every namespace of a set of catalog modules in every locale (or the ones listed), and returns how many it loaded. It takes what `import.meta.glob` returns, lazy or `{ eager: true }`, whole modules or (with `{ import: "default" }`) the namespaces themselves, and throws when the glob holds none.
- `watchMisses(listener)` hears the misses of the app's own instance, built with `onMissing: relayMisses` (from `@typedintl/core`) outside production, also when it was built before the test set-up ran. One watcher listens at a time, the newest still in place; the function it returns takes it away again.
- `createEchoI18n(i18n, { namespaces?, onMissing? })` is the app's `i18n` again (same locales, fallback, syntax, time zone and errors binding) with every message read as its key, the given namespaces loaded in every locale. Bind hooks to it with `createReactI18n`, for a test that asserts which message code chose. `echoNamespaces()` is the same as a `load` source.

```ts
// src/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

export default defineMessages({ title: "Checkout", total: "Total: {amount}" });

// src/i18n.ts
import { defineI18n, relayMisses } from "@typedintl/core";
import { namespaces } from "@typedintl/core/namespace";

export const i18n = defineI18n({
  locales: ["en", "fr"],
  load: namespaces(),
  onMissing: relayMisses, // in production, a reporter instead
});

// src/test-setup.ts
import { createMissRecorder, watchMisses } from "@typedintl/core/testing";
import { afterEach } from "vitest";

const misses = createMissRecorder({ strict: ["missing", "not-loaded"] });
watchMisses(misses.onMissing);
afterEach(() => {
  try {
    misses.verify(); // a read before its words loaded fails the test
  } finally {
    misses.clear();
  }
});

// src/checkout.test.ts
import { createEchoI18n, preloadAll } from "@typedintl/core/testing";
import { expect, it } from "vitest";
import checkout from "#locales/checkout";
import { i18n } from "./i18n";

it("reads the checkout words", async () => {
  await preloadAll(i18n, import.meta.glob("./locales/en/*.ts"));
  const t = await i18n.intl.loadNamespace(checkout);
  expect(t("title")).toBe("Checkout");
});

it("asks for the total", async () => {
  const echo = await createEchoI18n(i18n, { namespaces: [checkout] });
  const t = await echo.intl.loadNamespace(checkout);
  expect(t("total", { amount: "€5" })).toBe("total");
});
```

With the Vite plugin in your Vitest config, a lazy `import()` starts its words as in the browser and a route's `head`, loaders and `meta` find theirs loaded, so preload only the words a test reads outside components and routes.

## Mocking the hooks

When a test replaces your app's hooks with `vi.mock`, `@typedintl/core/testing` builds typed stand-ins. By default a key echoes its path, relative to the hook's namespace.

```ts group="mocks"
// i18n/adapter.ts
import { defineI18n } from "@typedintl/core/providers/react";

export const { useTranslations, useLocale } = defineI18n({
  messages: { hello: "Hello, {name}!" },
});

// hooks.test.ts
import { vi } from "vitest";
import {
  createUseLocaleMock,
  createUseTranslationsMock,
} from "@typedintl/core/testing";

vi.mock(import("./i18n/adapter"), async (importOriginal) => ({
  ...(await importOriginal()),
  useTranslations: createUseTranslationsMock({ values: "echo" }),
  useLocale: createUseLocaleMock("en"),
}));
```

`createUseTranslationsMock` takes the hook's type from where the mock goes: the `useTranslations` of a `vi.mock` factory, or an annotated variable. It does not infer a catalog through the real hook's overloads, which keeps type-checking of large test suites cheap. The constraint is `TranslationsHookShape`, so a place that is not a translations hook is still an error.

```ts group="mocks"
import { createUseTranslationsMock } from "@typedintl/core/testing";

const useTranslations: typeof import("./i18n/adapter").useTranslations =
  createUseTranslationsMock();
```

With no hook to read from, the type is `TranslationsHookMock<unknown>`. To type the mock by a catalog, pass type arguments. An `intl` option answers with the real messages of an instance over the same catalog:

```ts
import type { ReactNode } from "react";
import { defineI18n } from "@typedintl/core";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import { createUseTranslationsMock } from "@typedintl/core/testing";

const messages = { hello: "Hello, {name}!" } as const;
type Catalog = typeof messages;
const i18n = defineI18n({ messages, syntax: icuSyntax });

const useTranslations = createUseTranslationsMock<Catalog, "icu", ReactNode>({
  intl: i18n.forLocale("en"),
});
```

Fixtures go in `messages` (keyed relative to the namespace), and `syntax: icuSyntax` formats ICU fixtures. `createTypedTranslationMock<Catalog>()` gives a single typed translator, and `createTranslationMock()` an untyped one.

### Mocking the error client

`createErrorClientMock<typeof apiErrors>({ ... })` builds a stand-in `ErrorClient` for a component that calls `useErrorClient()`. Pass only the members the component uses; the loading surface (`ready`, `preload()`, `subscribe()`) is filled in as an already-loaded client, so adding to `ErrorClient` never breaks a mock. A member the test leaves out is `undefined`, so calling it throws and shows what the test has to provide.

```ts group="mocks"
// api-errors.ts
import { defineErrors } from "@typedintl/core/errors/registry";

export const apiErrors = defineErrors({
  name: "shop-api",
  version: "1.0.0",
  domains: ["cart"],
  codes: { "cart.empty": { status: 409 } },
});

// error-client.test.ts
import { createErrorClientMock } from "@typedintl/core/testing";
import type { apiErrors } from "./api-errors";

export const errors = createErrorClientMock<typeof apiErrors>({
  message: () => "Something went wrong.",
});
```

A hand-written object typed as `ErrorClient<...>` has to list `ready`, `preload()` and `subscribe()` itself.

## Testing server code

Locale detection takes a standard `Request`, so no HTTP server is needed:

```ts
import { detectLocaleDetails } from "@typedintl/core/server";
import { expect, it } from "vitest";

const config = { locales: ["en", "fr"], defaultLocale: "en" } as const;

it("prefers the cookie over Accept-Language", () => {
  const request = new Request("https://example.com/", {
    headers: { cookie: "locale=fr", "accept-language": "en" },
  });
  expect(detectLocaleDetails(request, config)).toEqual({
    locale: "fr",
    source: "cookie",
  });
});

it("falls back to the default", () => {
  const request = new Request("https://example.com/", {
    headers: { "accept-language": "de" },
  });
  expect(detectLocaleDetails(request, config)).toEqual({
    locale: "en",
    source: "default",
  });
});
```

For code that reads the request locale with `getRequestLocale()`, run it inside `runWithLocale("fr", () => ...)`. For a Hono or Express app, call the app with a `Request` and assert on the response body and headers (`Content-Language`, `Vary`); [Node servers](Integrating-with-Node-Servers#checks-and-tests) shows the full example. Translated API errors are tested with `createErrorResolver` the same way: feed it the raw wire payload, assert on `resolve(...).message`.

## Snapshots

- **Snapshot output, not catalogs.** A snapshot of a whole catalog changes whenever a translator edits copy and tells you nothing. Snapshot a rendered component or one formatted message in a fixed locale.
- **Keep snapshots inline and small.** `expect(html).toMatchInlineSnapshot()` of one component beats a file with fifty.
- **Pin the clock and the time zone.** Snapshots with relative times or dates break overnight. Pass `now` and `timeZone` to `createIntlFormatters` and `IntlProvider`, as above, and for dates inside messages `timeZone` to `createIntl` (with `createTestIntl`, which has no `timeZone` option, use `syntax: createICUSyntax({ timeZone: "UTC" })`).
- **Expect Intl differences.** Node versions ship different CLDR data, so abbreviations and spacing in compact numbers, long dates and lists can change between versions. Do not snapshot those across engines; assert on `toContain` or on the pieces you control.
- **Snapshot the locale you are testing, not all of them.** One snapshot per locale per component is a maintenance cost; reserve it for components with locale-dependent layout (RTL, long German words).

## Type-level tests

Because the guarantees are in the types, test them with `expectTypeOf` or `@ts-expect-error`. Vitest runs `*.test-d.ts` files with `vitest --typecheck`:

```ts
import { createIntl } from "@typedintl/core";
import { describe, expectTypeOf, it } from "vitest";

const en = { greeting: "Hello {name}" } as const;
const intl = createIntl({ defaultLocale: "en", locales: { en } });

describe("catalog types", () => {
  it("requires params", () => {
    // @ts-expect-error name is required
    intl.t("greeting");
    expectTypeOf(intl.t("greeting", { name: "Ada" })).toBeString();
  });
});
```

## The CLI in CI

`typedintl check` is the cheapest test of all: it fails on a key used in code but missing from the default catalog, a missing translation, a placeholder mismatch between locales, a missing plural category and invalid ICU, with no test code.

```bash
pnpm exec typedintl check --format github   # annotations on the pull request
```

Run it next to `tsc` and your unit tests; the exit code is `0` on success, `1` for findings and `2` for a usage error (see [CLI reference](CLI-Reference#exit-codes)). For a ready-made workflow, SARIF upload and a GitHub Action, see [CI](CI).

## A suggested split

| What                                                         | Where it is caught                           |
| ------------------------------------------------------------ | -------------------------------------------- |
| Wrong key, missing or extra param, wrong param type          | `tsc`                                        |
| Locale missing a key (`satisfies TranslationOf`, `LocaleShape`) | `tsc`                                     |
| Key built from variables the catalog lacks, unused key       | `typedintl check`                            |
| Missing translation, placeholder mismatch, plurals, empty text | `typedintl check`                          |
| Malformed ICU in a translation                               | `typedintl check`, or a render test          |
| Right text for a count, a locale or a component              | unit and component tests                     |
| A bad param value from outside the program (an API, storage) | `strictParams` (`createTestIntl` throws)     |
| A read before its namespace loaded                           | `verify()` with `strict: true`               |
| Missing key reached at runtime (dynamic key, loaded catalog) | `onMissing` in logs, `intl.missing` in tests |
