A client-side React app: typed hooks, namespaces imported from their catalog modules, words loaded per locale and per page, a lazy route behind Suspense, a persisted locale switcher, ICU messages precompiled so the parser stays out of the bundle, and forms with React Hook Form and Zod whose errors come from a typed contract shared with the backend.

The code below is copied from [`examples/react-vite`](https://github.com/Kentakoong/typedintl/tree/main/examples/react-vite), which is the source of truth: it is type-checked, passes `typedintl check`, and is built in CI. The whole i18n setup is `typedintl.config.ts`, `src/i18n/index.ts`, one `imports` entry in `package.json` and one plugin line in `vite.config.ts`. Run it with `pnpm --filter @typedintl-examples/react-vite dev`.

## Prerequisites

- React 19 (`useTranslations(checkout)` suspends with `use` until the namespace's words load; on React 18, preload the namespace before it renders), Vite, TypeScript 5.4 or newer.
- `pnpm add @typedintl/core react-hook-form zod` and `pnpm add -D @typedintl/cli`. Node 22.18 or newer to load `typedintl.config.ts` in the CLI.

## File layout

```text
package.json                  "imports": { "#locales/*": "./src/i18n/locales/en/*.ts" }
typedintl.config.ts           locales, syntax, catalog pattern, error namespaces (the CLI and the Vite plugin read it too)
vite.config.ts                typedintl() loads namespaces per locale and precompiles ICU
src/
  main.tsx                    waits for i18n.ready(), then renders
  App.tsx                     lazy route, Suspense
  api.ts                      fake backend: createProblems(apiErrors).toResponse(...)
  i18n/
    index.ts                  the ONE module that creates the instance
    app-errors.ts             the API's error registry, plus the browser's context params
    locales/en/<namespace>.ts the main language: defineMessages({ ... }), types every t()
    locales/de/<namespace>.ts plain words, satisfies TranslationOf<typeof ns>
    locales/de-CH/home.ts     sparse: only what differs from de
  components/                 home, checkout (lazy), signup-form, locale-switcher
```

The error contract (`apiErrors`) lives in a package shared with the backend, [`examples/api-contract`](https://github.com/Kentakoong/typedintl/tree/main/examples/api-contract), which `examples/node-hono` also imports. See the [error contract guide](Error-Contract).

**Why `.ts` catalogs, one file per namespace.** `defineMessages` keeps every message of the main language a string literal, so keys and ICU parameters are typed from it, and every other language is checked against it with `satisfies TranslationOf<typeof ns>`. Code imports a namespace by a name with no language (`#locales/checkout`) and the Vite plugin turns that import into a handle that loads the active locale's words, so a page fetches only the namespaces its code uses, in the locale it shows. `common`, `errors` and `errorWords` are shared; `home`, `checkout` and `signup` are features. Catalogs are TypeScript or JavaScript modules; `typedintl migrate --from json` writes them from JSON files.

## 1. Config and instance

```json
{
  "imports": { "#locales/*": "./src/i18n/locales/en/*.ts" }
}
```

The `imports` entry of `package.json` points each namespace name at the main language's file, so `import checkout from "#locales/checkout"` is typed from `src/i18n/locales/en/checkout.ts`.

```ts
// typedintl.config.ts
import { defineConfig } from "@typedintl/core/config";

// Read by the app (`defineI18n({ config })`), the CLI (`typedintl check`) and the Vite plugin.
export default defineConfig({
  // The first is the default. `de-CH` is sparse on purpose: it translates only what differs from
  // `de` (the `home` namespace); every other namespace falls back to `de`, its parent.
  locales: ["en", "de", "de-CH"],
  syntax: "icu",
  catalogs: "src/i18n/locales/{locale}/{namespace}.ts",
  include: ["src/**/*.{ts,tsx}"],
  // The shop's name reads the same in every locale: `untranslated` skips it.
  rules: { untranslated: ["warning", { allow: ["Typed Shop"] }] },
  // Rules of the app's own, loaded by the CLI alone, so they stay out of the bundle.
  customRules: "./typedintl.rules.ts",
  // Error messages are looked up by code, in `errors` then `errorWords`: `check` matches them
  // against the registry instead. The registry extends the API's, from a sibling package of the
  // workspace: the CLI loads modules from anywhere inside the workspace.
  errors: { registry: "src/i18n/app-errors.ts", namespace: ["errors", "errorWords"] },
});
```

```ts
// vite.config.ts
import { typedintl } from "@typedintl/cli/vite";
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

// typedintl() precompiles each catalog's ICU messages and swaps the parser out of the bundle.
export default defineConfig({ plugins: [typedintl(), react()] });
```

```ts
// src/i18n/index.ts
import { bindErrors } from "@typedintl/core/errors";
import { namespaces } from "@typedintl/core/namespace";
import { createReactI18n, type LocaleOf } from "@typedintl/core/providers/react";
// defineI18n from the ICU entry defaults to icuSyntax and leaves the simple syntax out of the bundle;
// the Vite plugin swaps in the parser-free build and precompiles each catalog.
import { defineI18n } from "@typedintl/core/syntax/icu";
import errors from "#locales/errors";
import errorWords from "#locales/errorWords";
import config from "../../typedintl.config";
import { appErrors } from "./app-errors";

// No catalog here: each namespace is its catalog module, imported where it is used.
// createReactI18n adds the bound hooks, as defineI18n from "@typedintl/core/providers/react" does.
export const i18n = createReactI18n(
  defineI18n({
    config,
    // Each namespace is the catalog module a component imports; its words load per locale.
    load: namespaces(),
    // Error messages are read from `errors`, then `errorWords`: a code missing from both, or a
    // wrong message in either, is a compile error here.
    errors: bindErrors(appErrors, {
      namespace: [errors, errorWords],
      // The registry's context params: any error message may use {appName}.
      context: { appName: "Typed Shop" },
    }),
  }),
);
export const { IntlProvider, useTranslations, useLocale, useErrorClient, T } = i18n;
export type Locale = LocaleOf<typeof i18n>;
```

A namespace is one file per locale. The main language's file wraps its words in `defineMessages`; every other language's file exports plain words, checked against it:

```ts
// src/i18n/locales/en/checkout.ts
import { defineMessages } from "@typedintl/core";

// Nested keys stay readable up to the type-level depth limit of 8 segments:
// `checkout.payment.card.errors.expired` is 5 deep.
export default defineMessages({
  title: "Checkout",
  summary: {
    items: "{count, plural, one {# item} other {# items}} in your cart",
    total: "Total: {amount, number}",
  },
  payment: {
    title: "Payment",
    card: {
      label: "Card number",
      submit: "Pay now",
      errors: {
        required: "Enter your card number.",
        expired: "This card expired {days, plural, one {# day} other {# days}} ago.",
      },
    },
  },
});
```

```ts
// src/i18n/locales/de/checkout.ts
import type { TranslationOf } from "@typedintl/core";
import type checkout from "#locales/checkout";

export default {
  title: "Kasse",
  summary: {
    items: "{count, plural, one {# Artikel} other {# Artikel}} im Warenkorb",
    total: "Summe: {amount, number}",
  },
  payment: {
    title: "Zahlung",
    card: {
      label: "Kartennummer",
      submit: "Jetzt bezahlen",
      errors: {
        required: "Gib deine Kartennummer ein.",
        expired: "Diese Karte ist vor {days, plural, one {# Tag} other {# Tagen}} abgelaufen.",
      },
    },
  },
} satisfies TranslationOf<typeof checkout>;
```

- `config` carries the locales and the default. The CLI reads the same file, so the app and `typedintl check` always agree.
- `load: namespaces()` is the whole loading setup: the instance holds no catalog. `typedintl()` turns each `#locales/...` import into a handle that loads the active locale's words, so `de` loads only when someone chooses it. A missing key falls back along the locale's chain (BCP 47 parents such as `de` for `de-CH`, then the default locale): the browser on `de-CH` loads `de-CH` and `de` words, never `en`. `namespaces({ preloadFallbacks: true })` loads the fallback languages up front. See [Lazy loading locales and namespaces](Organizing-Translations#lazy-loading-locales-and-namespaces).
- The import is a handle, not the words: `checkout.title` is a type error. Pass it to `useTranslations(checkout)`, or `useTranslations(checkout, "payment")` for a subtree.
- `defineI18n` from `@typedintl/core/syntax/icu` is `defineI18n` with `icuSyntax` as its default syntax, so the built-in simple syntax is not bundled (about 0.6 KB gzip less than `defineI18n` from `@typedintl/core` with `syntax: icuSyntax`). It only accepts an adapter as `syntax`, and a `config.syntax` other than `"icu"` (`"simple"` included) is a type error. `createReactI18n(i18n)` binds `IntlProvider`, `useTranslations`, `useLocale`, `useOnLocaleChange`, `T` and `useNow` to its instance, plus `useErrorClient` with an `errors` binding: the same object `defineI18n` from `@typedintl/core/providers/react` returns. `createIntl` from the ICU entry likewise defaults to `icuSyntax`.
- `typedintl()` from `@typedintl/cli/vite` resolves the namespace imports, writes the words a page uses as one JSON file per locale that the browser fetches, and precompiles each message into it (the German files carry their own IR). It also resolves `@typedintl/core/syntax/icu` to its parser-free build, so the parser is not in the bundle (`pnpm build` runs `scripts/assert-no-icu-parser.mjs` to prove it). Nothing is generated or committed; remove the plugin and the app still works, with the parser bundled and only the main language's words. See [Precompiling ICU](Message-Syntax#precompiling-icu-messages). The plugin also fails the build on a catalog key named `__proto__`, `constructor` or `prototype`, and marks the catalogs it could verify so loading them skips the runtime key scan: see [build-verified catalogs](Organizing-Translations#build-verified-catalogs).
- `errors: bindErrors(appErrors, { namespace: [errors, errorWords], context })` reads each error message from `errors`, then `errorWords`, checks that the two together hold every code of the contract, and adds `useErrorClient()`.

**`package.json`** (scripts)

```json
{
  "build": "tsc --noEmit && vite build && node scripts/assert-no-icu-parser.mjs",
  "i18n:check": "typedintl check --render-errors",
  "check": "pnpm typecheck && pnpm i18n:check"
}
```

An invalid ICU message fails `vite build` at its `file:line:column`, and in `vite dev` it shows in the error overlay. An edited language file updates in place, with no reload. `typedintl check` also holds each language file to its form (`language-file-form`): words only, nothing that runs.

## 2. Boot with the stored locale

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";
import { i18n, IntlProvider } from "./i18n";

const container = document.getElementById("root");
if (container === null) throw new Error("Missing #root element");

// ready() activates the stored or browser locale first, so the UI never flashes English.
// From then on every locale change is stored and <html lang> follows it.
void i18n.ready().then(() => {
  createRoot(container).render(
    <StrictMode>
      <IntlProvider>
        <App />
      </IntlProvider>
    </StrictMode>,
  );
});
```

`ready()` picks the stored locale, else the best match for `navigator.languages`, loads it, and from then on stores every change and keeps `<html lang>` in sync. There is no storage module and no `useOnLocaleChange` call:

```tsx
// src/components/locale-switcher.tsx
import common from "#locales/common";
import { i18n, useLocale, useTranslations } from "../i18n";

export function LocaleSwitcher() {
  const t = useTranslations(common);
  const [locale, setLocale] = useLocale(); // changes are stored and <html lang> follows
  return (
    <label>
      {t("language.label")}
      <select
        value={locale}
        onChange={(event) => {
          const next = i18n.locales.find((candidate) => candidate === event.target.value);
          if (next !== undefined) void setLocale(next);
        }}
      >
        {i18n.locales.map((code) => (
          <option key={code} value={code}>
            {t(`language.${code}`)}
          </option>
        ))}
      </select>
    </label>
  );
}
```

## 3. Lazy namespaces with Suspense

A component imports its namespace by name and passes it to `useTranslations`; the keys and params of every `t()` come from that import:

```tsx
// src/components/home.tsx
import { useState } from "react";
import home from "#locales/home";
import { useTranslations } from "../i18n";

export function Home() {
  const t = useTranslations(home);
  const [count, setCount] = useState(1);
  return (
    <section>
      <h1>{t("title", { name: "Ada" })}</h1>
      <p>{t("subtitle")}</p>
      {/* Rich text: each ICU tag gets a renderer and the result is a ReactNode. */}
      <p>
        {t("terms", {
          link: (children) => (
            <a href="https://example.com/terms" rel="noreferrer">
              {children}
            </a>
          ),
        })}
      </p>
      <p>{t("inbox", { count })}</p>
      <button type="button" onClick={() => setCount((value) => value + 1)}>
        {t("actions.add")}
      </button>
      <button type="button" onClick={() => setCount(0)}>
        {t("actions.clear")}
      </button>
    </section>
  );
}
```

A namespace of a workspace package is imported the same way, through that package's `exports` (`import order from "@acme/ui/locales/order"`), and its words load with the app's.

```tsx
// src/components/checkout.tsx
import { useState } from "react";
import checkout from "#locales/checkout";
import { useTranslations } from "../i18n";

/**
 * Loaded with `React.lazy`. Its words come with it: the plugin sees that this module imports the
 * `checkout` namespace and starts loading it beside the `import()` of this chunk.
 */
export default function Checkout() {
  const t = useTranslations(checkout);
  const [card, setCard] = useState("");
  return (
    <section>
      <h1>{t("title")}</h1>
      <p>{t("summary.items", { count: 3 })}</p>
      <p>{t("summary.total", { amount: 59.9 })}</p>
      <h2>{t("payment.title")}</h2>
      <label>
        {t("payment.card.label")}
        <input value={card} onChange={(event) => setCard(event.target.value)} />
      </label>
      <p role="alert">
        {card.trim().length === 0
          ? t("payment.card.errors.required")
          : t("payment.card.errors.expired", { days: 3 })}
      </p>
      <button type="button">{t("payment.card.submit")}</button>
    </section>
  );
}
```

```tsx
// src/App.tsx
import { lazy, Suspense, useState } from "react";
import common from "#locales/common";
import { Home } from "./components/home";
import { LocaleSwitcher } from "./components/locale-switcher";
import { SignUpForm } from "./components/signup-form";
import { useTranslations } from "./i18n";

const Checkout = lazy(() => import("./components/checkout"));

type Page = "home" | "checkout" | "signUp";
const pages = ["home", "checkout", "signUp"] as const satisfies readonly Page[];

export function App() {
  const t = useTranslations(common);
  const [page, setPage] = useState<Page>("home");
  return (
    <>
      <header>
        <strong>{t("appName")}</strong>
        <nav>
          {pages.map((name) => (
            <button
              key={name}
              type="button"
              aria-current={name === page}
              onClick={() => setPage(name)}
            >
              {t(`nav.${name}`)}
            </button>
          ))}
        </nav>
        <LocaleSwitcher />
      </header>
      <main>
        {page === "home" ? <Home /> : null}
        {page === "signUp" ? <SignUpForm /> : null}
        {page === "checkout" ? (
          <Suspense fallback={<p>{t("loading")}</p>}>
            <Checkout />
          </Suspense>
        ) : null}
      </main>
    </>
  );
}
```

`React.lazy` splits the code, and the plugin requests the `checkout` words beside that chunk: it groups each locale's words by the code that uses them, so `de` is one file for the shell's namespaces and one for the checkout's. `useTranslations(checkout)` suspends until the words arrive, so one `Suspense` boundary covers both. With `typedintl({ loaderFunctions: ["lazy"] })`, the `import()` itself resolves only once its words have loaded. Outside React (a toast fired from a module, a script), `await i18n.intl.loadNamespace(checkout)` first.

**How the build groups the words.** In a build, the plugin puts each namespace's words in chunks by who loads them, so the first load stays small however many namespaces there are:

- Namespaces that only lazy pages use, and whose files total under 6 KiB of source, are packed in order into shared chunks of at most 12 KiB, in every language alike, apart from the words only the entry reads. A chunk is named by the groups it holds, so most keep their names when an unrelated page changes. A namespace the entry loads and pages use keeps a chunk of its own, so the entry never downloads a page's words, and a group of 6 KiB or more keeps its own chunk too. In an app with 40 lazy pages this is 48 chunks instead of 126.
- Words the entry imports statically (a source language's words that route loaders in the entry read, which its namespaces also import lazily) are packed together, apart from the lazy ones, so they stay in the entry's own download and bring no lazy page's words with them.
- On Vite 8 the small startup files each namespace would add to the first load are one file, and the library code it uses is a separate file that an edit to your words does not rename.
- The shared runtime chunk holds only modules that import no words. A chunk import cycle between the entry, the descriptors and the runtime (which would crash the app at startup, `Cannot access 'w' before initialization`) fails the build with an error that names the option turning typedintl's chunk groups off: `output.codeSplitting: false` on Vite 8, or an object `output.manualChunks` on Vite 6 and 7.
- When the plugin finds the namespaces a route's code reads, it follows an import only if the importing module's transformed code still has it. A TanStack Start route that calls a server function therefore builds for the browser even when that function's module imports a server-only module (`@tanstack/react-start/server-only`): the framework strips the function's body and those imports.

Words written to words files are unchanged by any of this.

## 4. Errors: one contract for the form and the backend

```ts
// src/api.ts
import { apiErrors } from "@typedintl-examples/api-contract";
import { createProblems } from "@typedintl/core/errors";
import type { SignUpValues } from "./components/signup-form";

const problems = createProblems(apiErrors);

/**
 * A stand-in for `fetch("/api/signup")`: it answers like the real backend in
 * `examples/node-hono`, with RFC 9457 `application/problem+json` built from the same contract,
 * so a wrong code or param is a compile error. Replace it with your own `fetch`.
 */
export function signUp(values: SignUpValues): Promise<Response> {
  try {
    if (values.password === "server-error") throw new Error("the database is down");
    if (values.email === "taken@example.com") {
      throw problems.validation([
        problems.field("email", "auth.email_taken", { email: values.email }),
      ]);
    }
    return Promise.resolve(Response.json({ ok: true }, { status: 201 }));
  } catch (error) {
    return Promise.resolve(problems.toResponse(error)); // anything else becomes a 500
  }
}
```

```tsx
// src/components/signup-form.tsx
import { apiErrors } from "@typedintl-examples/api-contract";
import type { Problem } from "@typedintl/core/errors";
import {
  applyRHFApiErrors,
  createZodV4ErrorMap,
  formatFieldError,
  typedResolver,
} from "@typedintl/core/forms";
import { useState } from "react";
import { useForm } from "react-hook-form";
import * as z from "zod";
import signup from "#locales/signup";
import { signUp } from "../api";
import { useErrorClient, useTranslations } from "../i18n";
import type { AppErrors } from "../i18n/app-errors";

// Zod issues become registry codes (`validation.min_length { min: 8 }`), encoded in the message
// and translated when rendered, so a locale switch re-translates errors already on screen.
z.config({ customError: createZodV4ErrorMap({ registry: apiErrors }) });

const schema = z.object({ email: z.email(), password: z.string().min(8) });
export type SignUpValues = z.infer<typeof schema>;

export function SignUpForm() {
  const t = useTranslations(signup);
  const errors = useErrorClient(); // follows the active locale
  const [done, setDone] = useState<string | null>(null);
  const [failed, setFailed] = useState<Problem<AppErrors> | null>(null);
  const form = useForm({ resolver: typedResolver(schema) });
  const { errors: formErrors } = form.formState;

  const onSubmit = form.handleSubmit(async (values) => {
    const response = await signUp(values);
    setFailed(null);
    if (response.ok) {
      setDone(values.email);
      return;
    }
    // Decode the problem, then hand codes and params to the form: they stay untranslated.
    const problem = await errors.parse(response);
    setFailed(problem);
    applyRHFApiErrors(
      form.setError,
      errors.toFormErrors(problem, { fields: ["email", "password"] }),
    );
  });

  // Presented on each render, so it follows the locale like the field errors.
  const shown = failed === null ? undefined : errors.present(failed);

  return (
    <form onSubmit={onSubmit} noValidate>
      <h1>{t("title")}</h1>
      <p>{t("hint")}</p>
      <label>
        {t("email")}
        <input type="email" {...form.register("email")} />
      </label>
      <p role="alert">{formatFieldError(formErrors.email, errors.t)}</p>
      <label>
        {t("password")}
        <input type="password" {...form.register("password")} />
      </label>
      <p role="alert">{formatFieldError(formErrors.password, errors.t)}</p>
      <p role="alert">{formatFieldError(formErrors.root?.["serverError"], errors.t)}</p>
      {/* `messageKey` says which message was shown: the generic server one invites a retry. */}
      {shown !== undefined && (shown.retryable || shown.messageKey === "generic.server.message") ? (
        <p role="status">{t("retry")}</p>
      ) : null}
      <button type="submit">{t("submit")}</button>
      {done === null ? null : <p>{t("success", { email: done })}</p>}
    </form>
  );
}
```

- `createZodV4ErrorMap({ registry })` makes Zod produce encoded registry codes (`validation.min_length { min: 8 }`), and `typedResolver(schema)` stores them in form state. The same `errors.validation.*` messages serve client validation and server problems, so there is no separate `validation` namespace.
- `api.ts` builds its responses with `createProblems(apiErrors)`: `problems.field("email", "auth.email_taken", { email })` is checked against the contract. Replace it with your `fetch`.
- `errors.parse(response)` decodes any failure (a problem body, a network error, an unknown code) into one `Problem`, and `toFormErrors` hands codes and params to `applyRHFApiErrors`: field errors land on their fields, the rest on `root.serverError`.
- Everything stays untranslated in form state. `formatFieldError(error, errors.t)` translates at render time and `useErrorClient()` re-renders on a locale change, so errors already on screen switch language without a new request.
- An error with no translation shows its text or key in development and tests, so the gap is seen; a production build renders the translated `validation.invalid` message instead, or `""` when the catalog has none. Pass `untranslated: "show"` or `"hide"` to pick one everywhere.
- `errors.present(failed)` says which catalog key its message came from (`messageKey`), so the form offers a retry after the generic server message.

The error copy is two namespaces: `errors` holds a message for every code of the contract, and `errorWords` the words any error may show (generic copy, support text, enum labels). The registry the browser checks them against is the API's, extended with the context params only the browser fills in:

```ts
// src/i18n/app-errors.ts
import { apiErrors } from "@typedintl-examples/api-contract";
import { defineErrors, p } from "@typedintl/core/errors/registry";

// The API's codes, plus `{appName}`: the browser fills it in and the server never sends it.
export const appErrors = defineErrors({
  name: apiErrors.name,
  version: apiErrors.version,
  domains: [],
  extends: [apiErrors],
  codes: {},
  context: { appName: p.string() },
});

export type AppErrors = typeof appErrors;
```

```ts
// src/i18n/locales/en/errors.ts
import { defineMessages } from "@typedintl/core";
import { errorMessages } from "@typedintl/core/errors";
import { appErrors } from "../../app-errors";

// The copy of every API error code, checked against the registry where it is written: an undeclared
// {param}, a wrong placeholder type or a code the contract lacks is a compile error naming the key.
// It is one part (`part: true`) of the error messages: `bindErrors` checks that `errors` and
// `errorWords` together hold every code. Every locale's errors files use errorMessages the same way.
export default defineMessages(
  errorMessages(appErrors, "icu", { part: true })({
    auth: {
      email_taken: { message: "{email} is already registered.", title: "Email already registered" },
    },
    credits: {
      not_found: { message: "We could not find credit account {id}." },
      insufficient: {
        message:
          "You need {required, plural, one {# credit} other {# credits}}; you have {balance}.",
      },
    },
    validation: {
      failed: { message: "Please fix the highlighted fields." },
      required: { message: "This field is required." },
      min: { message: "Must be at least {min, number}." },
      max: { message: "Must be at most {max, number}." },
      greater_than: { message: "Must be greater than {min, number}." },
      less_than: { message: "Must be less than {max, number}." },
      min_date: { message: "Must be {min} or later." },
      max_date: { message: "Must be {max} or earlier." },
      min_length: {
        message: "Must be at least {min, plural, one {# character} other {# characters}}.",
      },
      max_length: {
        message: "Must be at most {max, plural, one {# character} other {# characters}}.",
      },
      length: { message: "Must be exactly {length} long." },
      one_of: { message: "Choose one of {values}." },
      format: { message: "Enter a valid {format}." },
      type: { message: "Expected {expected}." },
    },
    request: {
      malformed: { message: "The request was malformed." },
      not_found: { message: "Not found." },
      body_too_large: { message: "The request is too large." },
    },
  }),
);
```

```ts
// src/i18n/locales/en/errorWords.ts
import { defineMessages } from "@typedintl/core";
import { errorMessages } from "@typedintl/core/errors";
import { appErrors } from "../../app-errors";

// The words any error may show, whatever its code, read where `errors` has no such key.
// `{appName}` is a context param of the registry, so any of these may use it.
export default defineMessages(
  errorMessages(appErrors, "icu", { part: true })({
    enums: { length_unit: { characters: "characters", items: "items" } },
    generic: {
      client: { message: "That didn't work. Check and try again." },
      server: { message: "Something went wrong at {appName}." },
      network: { message: "You appear to be offline." },
    },
    support: "Error ID: {id}",
  }),
);
```

`errorMessages(appErrors, "icu", { part: true })({...})` types each code's translation where it is written: an undeclared `{param}`, a wrong placeholder type or a code the contract lacks is a compile error naming the key, and `bindErrors` checks at the `defineI18n` call that the two namespaces together hold every code. `part: true` is what lets one namespace hold only some of the messages; see [Spreading messages over namespaces](Error-Contract#spreading-messages-over-namespaces). The Vite plugin and `typedintl check` read through the wrapper. With `errors.registry` and `errors.namespace` in the config, `typedintl check` matches the two namespaces against the registry in every locale (missing and orphan messages, undeclared or optional params, labels of printed enums, generic copy), reports a message missing from both under the first, and needs no `ignoreUnused` entry even though messages are looked up by code.

`present()` gives a `title` (the code's, else the generic title of its status), a `message` that never repeats it, and `supportText` when the person can only report the problem. Render all three. For copy that depends on the screen, such as "save your edits first", declare a context param and read `presentation.contextUsed` (see [Context params](Error-Contract#context-params)). A registry from `contract pull` gets its context params through a client wrapper, as `app-errors.ts` does here; point `errors.registry` at the wrapper.

## SSR and hydration

This is a client-only app, so there is no hydration step. If you later add SSR, see [TanStack Start](Integrating-with-TanStack-Start) or [Next.js](Integrating-with-Next.js): the instance must be created per request from the same data the browser uses, and the page sends its namespaces' words with it.

## Testing

- Component tests: `createEchoI18n(i18n, { namespaces: [checkout] })` from `@typedintl/core/testing` is the app's instance again with every message read as its key; bind hooks to it with `createReactI18n`. For real text, `preloadAll(i18n, import.meta.glob("./locales/en/*.ts"))` loads every namespace in every locale. See [Testing React components](Testing#testing-react-components).
- `createTestIntl` throws on a bad param (a missing one, a string for a `plural`); pass `strictParams: "warn"` or `false` for a test that passes one on purpose. In the app, outside production, a bad param warns once per message.
- Vitest loads `vite.config.ts`, plugin included, so a lazy `import()` starts its words as in the browser. Under Vitest (`VITEST` set, or `mode: "test"`) `typedintl()` still precompiles catalogs but leaves `@typedintl/core/syntax/icu`, with its parser, in place, so `createTestIntl` with inline ICU messages formats as usual. `typedintl({ precompile: true })` aliases in tests too.
- Run `pnpm build` to check types, ICU syntax and the parser-free bundle in one go.

## Common pitfalls

- **Every `t()` argument is `never`.** The instance module and a module it depends on import each other. Keep language files free of imports from the instance.
- **Reading the words from the import.** `import checkout from "#locales/checkout"` is a handle, not the words: `checkout.title` is a type error. Pass it to `useTranslations`, or read the main language's words with `defaultWords(checkout)`.
- **`@typedintl/core/server` in the browser.** It uses `node:async_hooks`. Detect on the client with `i18n.ready()`, which reads `navigator.languages`.
- **A language file the plugin cannot read statically.** Values built at runtime (function calls, template literals with `${}`, imports from non-catalog modules, `let` bindings, top-level statements that change an export) cannot be fully precompiled. The plugin warns and that one catalog module keeps the parser, so it stays correct but its chunk is larger; `typedintl check` reports it under `language-file-form`.
- **Formatting strings that are not in a catalog** (from a TMS or a user) needs the parser: list the modules that do it in `typedintl({ exclude: ["src/admin/**"] })`. Imports of `@typedintl/core/syntax/icu` from `node_modules` always keep it.
- **Words that must never wait for a load**, such as a fatal error screen: `defineMessages(words, { bundled: true })` ships every language with the code that imports it, and `bundledWords(ns)` reads them at once. Keep such namespaces small.
- **Generic copy as a string.** `generic.client` is `{ message, title? }`, not a string. `typedintl check` reports a string and says where to move it.
