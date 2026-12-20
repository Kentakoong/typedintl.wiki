Localized JSON APIs and emails on Node: locale detection middleware, a per-request `runWithLocale` scope, `Vary` and `Set-Cookie` handling, typed RFC 9457 problem details shared with the frontend and localized in the request locale, and text rendered with `t()` from namespaces loaded in the request locale.

The code below is copied from [`examples/node-hono`](https://github.com/Kentakoong/typedintl/tree/main/examples/node-hono), which is the source of truth: it is type-checked, passes `typedintl check`, and has a test suite. The whole i18n setup is `typedintl.config.ts`, `src/i18n.ts` and one `imports` entry in `package.json`. Run it with `pnpm --filter @typedintl-examples/node-hono dev` and test it with `pnpm --filter @typedintl-examples/node-hono test`.

## Prerequisites

- Node 22.18 or newer (the example runs its TypeScript sources directly; the `@typedintl/cli/register` hook needs 22.15+), Hono, Zod 4.
- `pnpm add @typedintl/core hono @hono/node-server zod` and `pnpm add -D @typedintl/cli`.

## File layout

```text
typedintl.config.ts         locales, syntax, catalog pattern (the CLI reads it too)
package.json                "#locales/*" import, scripts that run Node with the register hook
src/
  server.ts                 starts the Node server
  app.ts                    routes, i18nMiddleware, problemHandler
  i18n.ts                   defineI18n + createProblems: the whole setup
  emails.ts                 text rendering with t()
  locales/<locale>/<namespace>.ts   common.ts, emails.ts, errors.ts
test/app.test.ts            node:test against app.request()
```

The error contract (`apiErrors`) lives in a package shared with the frontend, [`examples/api-contract`](https://github.com/Kentakoong/typedintl/tree/main/examples/api-contract), which `examples/react-vite` also imports. See the [error contract guide](Error-Contract).

**Why `.ts` catalogs, one file per namespace.** Each namespace is a catalog module: the main language's file is `export default defineMessages({ ... })`, which types the keys and ICU parameters from the words, and its import is the namespace. Other languages' files are plain words checked against it. `common` and `errors` are shared; `emails` is its own namespace because translators handle it separately and only the mail code reads it.

## 1. Config and catalogs

```ts
// typedintl.config.ts
import { defineConfig } from "@typedintl/core/config";

// Read by the app (`defineI18n({ config })`) and by the CLI (`typedintl check`).
export default defineConfig({
  locales: ["en", "de"], // the first is the default
  syntax: "icu",
  catalogs: "src/locales/{locale}/{namespace}.ts",
  include: ["src/**/*.ts"],
  // `errors.*` messages are looked up by code: `check` matches them against the registry instead.
  errors: { registry: "../api-contract/src/errors.ts" },
});
```

Code imports a namespace by a name with no language, from one `imports` entry that points at the main language's files. The scripts run Node with `--import @typedintl/cli/register`, whose module hooks turn that import into the namespace with a loader per locale:

```json
{
  "type": "module",
  "imports": { "#locales/*": "./src/locales/en/*.ts" },
  "scripts": {
    "dev": "node --import @typedintl/cli/register --watch src/server.ts",
    "start": "node --import @typedintl/cli/register src/server.ts",
    "test": "node --import @typedintl/cli/register --test test/*.test.ts",
    "check": "tsc --noEmit && typedintl check --render-errors"
  }
}
```

```ts
// src/locales/en/common.ts
import { defineMessages } from "@typedintl/core";

// The default locale is the source of truth: `defineMessages` types keys and ICU parameters from
// the words, and its import is the namespace (`intl.loadNamespace(common)`).
export default defineMessages({
  greeting: "Hello, {name}!",
  cart: "{count, plural, =0 {Your cart is empty} one {# item in your cart} other {# items in your cart}}",
});
```

```ts
// src/locales/de/common.ts
import type { TranslationOf } from "@typedintl/core";
import type common from "#locales/common";

export default {
  greeting: "Hallo, {name}!",
  cart: "{count, plural, =0 {Dein Warenkorb ist leer} one {# Artikel in deinem Warenkorb} other {# Artikel in deinem Warenkorb}}",
} satisfies TranslationOf<typeof common>;
```

```ts
// src/locales/en/errors.ts
import { apiErrors } from "@typedintl-examples/api-contract";
import { defineMessages } from "@typedintl/core";
import { errorMessages } from "@typedintl/core/errors";

// Every API error code of the contract, plus the generic copy, checked against the registry where
// it is written: a missing code, an undeclared {param} or a wrong placeholder type is a compile
// error naming the key. Every locale's errors catalog uses errorMessages the same way.
export default defineMessages(
  errorMessages(
    apiErrors,
    "icu",
  )({
    auth: {
      email_taken: { message: "{email} is already registered.", title: "Email already registered" },
    },
    credits: {
      not_found: {
        message: "We could not find credit account {id}.",
        title: "Credit account not found",
      },
      insufficient: {
        message:
          "You need {required, plural, one {# credit} other {# credits}}; you have {balance}.",
        title: "Not enough credits",
      },
    },
    validation: {
      failed: { message: "Some fields need attention.", title: "Validation failed" },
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
      malformed: { message: "The request was malformed.", title: "Bad request" },
      not_found: {
        message: "We could not find what you were looking for.",
        title: "Not found",
      },
      body_too_large: { message: "The request is too large." },
    },
    enums: { length_unit: { characters: "characters", items: "items" } },
    generic: {
      client: { message: "That didn't work. Check and try again." },
      server: {
        title: "Something went wrong",
        message: "Something went wrong on our side.",
      },
      network: { title: "You're offline", message: "Check your connection." },
    },
    support: "Error ID: {id}",
  }),
);
```

<details>
<summary>The German errors catalog</summary>

```ts
// src/locales/de/errors.ts
import { apiErrors } from "@typedintl-examples/api-contract";
import type { TranslationOf } from "@typedintl/core";
import { errorMessages } from "@typedintl/core/errors";
import type errors from "#locales/errors";

// Checked against the contract like the English catalog: a missing or stale code, an undeclared
// {param} or a wrong placeholder type is a compile error naming the key.
export default errorMessages(
  apiErrors,
  "icu",
)({
  auth: {
    email_taken: {
      message: "{email} ist bereits registriert.",
      title: "E-Mail bereits registriert",
    },
  },
  credits: {
    not_found: {
      message: "Wir haben das Guthabenkonto {id} nicht gefunden.",
      title: "Guthabenkonto nicht gefunden",
    },
    insufficient: {
      message:
        "Du brauchst {required, plural, one {# Guthaben} other {# Guthaben}}, hast aber {balance}.",
      title: "Nicht genug Guthaben",
    },
  },
  validation: {
    failed: {
      message: "Einige Felder müssen korrigiert werden.",
      title: "Validierung fehlgeschlagen",
    },
    required: { message: "Dieses Feld ist erforderlich." },
    min: { message: "Muss mindestens {min, number} sein." },
    max: { message: "Darf höchstens {max, number} sein." },
    greater_than: { message: "Muss größer als {min, number} sein." },
    less_than: { message: "Muss kleiner als {max, number} sein." },
    min_date: { message: "Darf nicht vor {min} liegen." },
    max_date: { message: "Darf nicht nach {max} liegen." },
    min_length: {
      message: "Muss mindestens {min, plural, one {# Zeichen} other {# Zeichen}} lang sein.",
    },
    max_length: {
      message: "Darf höchstens {max, plural, one {# Zeichen} other {# Zeichen}} lang sein.",
    },
    length: { message: "Muss genau {length} lang sein." },
    one_of: { message: "Wähle eines von {values}." },
    format: { message: "Gib {format} im richtigen Format ein." },
    type: { message: "Erwartet wurde {expected}." },
  },
  request: {
    malformed: { message: "Die Anfrage war fehlerhaft.", title: "Ungültige Anfrage" },
    not_found: {
      message: "Wir haben nicht gefunden, wonach du gesucht hast.",
      title: "Nicht gefunden",
    },
    body_too_large: { message: "Die Anfrage ist zu groß." },
  },
  enums: { length_unit: { characters: "Zeichen", items: "Einträge" } },
  generic: {
    client: { message: "Das hat nicht geklappt. Prüfe die Eingaben und versuche es erneut." },
    server: {
      title: "Etwas ist schiefgelaufen",
      message: "Auf unserer Seite ist etwas schiefgelaufen.",
    },
    network: { title: "Du bist offline", message: "Prüfe deine Verbindung." },
  },
  support: "Fehler-ID: {id}",
}) satisfies TranslationOf<typeof errors>;
```

</details>

The `errors` section lists every code of the contract with its message (and an optional `title`, used as the problem title), plus the generic copy: `generic.client`, `generic.server` and `generic.network`, each `{ message, title? }`, and optionally a 4xx or 5xx status (`generic.404`) tried before its class. Clients show it for codes they don't know, and for messages whose params cannot be shown. `errorMessages(apiErrors, "icu")` makes a missing code or an undeclared `{param}` a compile error in this file, and `de/errors.ts` uses `errorMessages` the same way, with `satisfies TranslationOf<typeof errors>` checking it against the shape of `en`. `errors.registry` in the config lets `typedintl check` run the same rules on every locale and treat the section as used, since messages are looked up by code.

## 2. The instance and the problems

```ts
// src/i18n.ts
import { apiErrors } from "@typedintl-examples/api-contract";
import { defineI18n } from "@typedintl/core";
import { bindErrors, createProblems } from "@typedintl/core/errors";
import { namespaces } from "@typedintl/core/namespace";
import { icuSyntax } from "@typedintl/core/syntax/icu";
import errors from "#locales/errors";
import config from "../typedintl.config.ts";

// One shared instance, and no catalog here: each namespace is its catalog module, loaded in the
// request locale (`await c.var.intl.loadNamespace(common)`).
export const i18n = defineI18n({
  config,
  syntax: icuSyntax,
  load: namespaces(),
  errors: bindErrors(apiErrors, { namespace: errors }), // a missing or wrong message is a compile error
});

// Problems are localized as they are thrown, synchronously: their words load once, at startup.
await Promise.all(i18n.locales.map((locale) => i18n.intl.loadNamespace(errors, locale)));

// Typed problems; `title` and `detail` are localized from the catalog in the request locale.
export const problems = createProblems(apiErrors, {
  localize: i18n,
  onInternal: (error, requestId) => console.error(requestId, error),
});
```

One instance serves every request: it never changes locale. `i18n.forLocale(locale)` returns an immutable view fixed to one locale (cached), so concurrent requests cannot overwrite each other. `load: namespaces()` means the instance holds no catalog: each namespace loads per locale the first time a request asks for it, then is shared. The `errors` namespace loads in every locale at startup, because `createProblems(apiErrors, { localize: i18n })` fills each problem's `title` and `detail` synchronously, as it is thrown, in the request locale. If messages format dates (`{d, date}` in an email), set `timeZone` on `defineI18n` (`"UTC"` or the zone your users expect): a server otherwise formats them in its host's zone.

## 3. The app

```ts
// src/app.ts
import { i18nMiddleware, problemHandler, type I18nEnv } from "@typedintl/core/server/hono";
import { Hono } from "hono";
import * as z from "zod";
import common from "#locales/common";
import { renderWelcomeEmail } from "./emails.ts";
import { i18n, problems } from "./i18n.ts";

const signUpSchema = z.object({ email: z.email(), password: z.string().min(8) });
const spendSchema = z.object({ amount: z.coerce.number().int().positive().default(1) });
const registered = new Set(["taken@example.com"]);
const credits = new Map([["ada", 3]]);

export const app = new Hono<I18nEnv<typeof i18n>>();

app.use(i18nMiddleware(i18n)); // c.var.locale, c.var.intl, c.var.t, Vary, Content-Language
app.onError(problemHandler(problems)); // every thrown problem becomes localized problem+json
app.notFound(() => {
  throw problems.problem("request.not_found");
});

app.get("/", async (c) => {
  // The `common` namespace in the request locale (loaded once per locale, then shared).
  const t = await c.var.intl.loadNamespace(common);
  return c.json({ locale: c.var.locale, message: t("greeting", { name: "Ada" }) });
});

app.get("/api/cart", async (c) => {
  const count = Number(c.req.query("items") ?? "0");
  const t = await c.var.intl.loadNamespace(common);
  return c.json({ summary: t("cart", { count }) });
});

app.post("/api/signup", async (c) => {
  const parsed = signUpSchema.safeParse(await c.req.json().catch(() => null));
  // Zod issues map onto registry codes: validation.format { format: "email" }, validation.min_length { min: 8 }, ...
  if (!parsed.success) throw problems.validation(parsed.error.issues);
  if (registered.has(parsed.data.email)) {
    throw problems.validation([
      problems.field("email", "auth.email_taken", { email: parsed.data.email }),
    ]);
  }
  return c.json({ ok: true }, 201);
});

app.get("/api/credits/:id", (c) => {
  const id = c.req.param("id");
  const balance = credits.get(id);
  if (balance === undefined) throw problems.problem("credits.not_found", { id });
  return c.json({ id, balance });
});

app.post("/api/credits/:id/spend", (c) => {
  const id = c.req.param("id");
  const balance = credits.get(id);
  if (balance === undefined) throw problems.problem("credits.not_found", { id });
  const parsed = spendSchema.safeParse(c.req.query());
  if (!parsed.success) throw problems.validation(parsed.error.issues);
  const required = parsed.data.amount;
  if (required > balance) throw problems.problem("credits.insufficient", { required, balance });
  credits.set(id, balance - required);
  return c.json({ id, balance: balance - required });
});

app.get("/emails/welcome", async (c) => {
  const email = await renderWelcomeEmail(c.var.intl, c.req.query("name") ?? "Ada", 3);
  return c.text(`${email.subject}\n\n${email.text}\n`);
});
```

`i18nMiddleware(i18n)` replaces a hand-written middleware. It:

- detects from `?lang=` (explicit choice), then the cookie, then `Accept-Language`, then the default; a tag from the cookie or `Accept-Language` may use `_` for `-` (`de_DE` matches `de`);
- sets `c.var.locale`, `c.var.intl` (the cached `forLocale` view) and `c.var.t`;
- runs the handler inside `runWithLocale`, so `getRequestLocale()` works in any async code below;
- merges `Vary: Accept-Language, Cookie` and sets `Content-Language`;
- sets `Set-Cookie` only for an explicit `?lang=` choice the cookie does not hold yet.

Handlers read words with `await c.var.intl.loadNamespace(common)`, which returns a `t` bound to that namespace in the request locale.

Options: `queryParam` (`"lang"`, or `false` to ignore the query: any site can link to `?lang=`, so turn it off where a cross-site link must not change a visitor's stored locale), `cookie` (a name, cookie options with `domain`, `path`, `secure`, `sameSite` and `maxAge`, or `false`), `vary` and `path` (detect from the first path segment too). The cookie options are checked when the middleware is created: a name, path, domain or `maxAge` not valid in a cookie, a `sameSite` other than `Lax`, `Strict` or `None` (case-sensitive), or `sameSite: "None"` without `secure: true` throws a `TypeError` at startup.

`createLocaleMiddleware` from `@typedintl/core/server` does the same for any Web-standard runtime (`(request, next) => Promise<Response>`), with the same routing options.

### Pages that start with the locale

When every page URL starts with the locale, the middleware routes too. Trimmed from the example's `test/routing.test.ts`:

```ts
// src/site.ts
import { serializeLocaleCookie } from "@typedintl/core";
import { i18nMiddleware, type I18nEnv } from "@typedintl/core/server/hono";
import { Hono } from "hono";
import { i18n } from "./i18n.ts";

// A site under `/docs` whose pages start with the locale (`/docs/de/intro`).
export const site = new Hono<I18nEnv<typeof i18n>>();
site.use(
  i18nMiddleware(i18n, {
    basePath: "/docs",
    redirect: true,
    ignoredPaths: ["/api"],
    preferred: (request) => request.headers.get("x-account-locale"),
  }),
);
site.get("/docs/:locale/intro", (c) => c.text(`intro in ${c.var.locale}`));
site.post("/docs/sign-out", (c) => {
  c.header("Set-Cookie", serializeLocaleCookie(null)); // deletes the locale cookie
  return c.body(null, 204);
});
```

- `basePath`: the path the app is served under. The locale is the first segment after it.
- `redirect`: a `GET` or `HEAD` page request whose path does not name its locale exactly is redirected to the URL that does (`/docs/intro?ref=nav` to `/docs/de/intro?ref=nav`), keeping the query. `Location` is a path on the request's origin. A redirect that depends on the cookie, `Accept-Language` or the preferred locale is a `307` with `Cache-Control: no-store` and `Vary`; one that only fixes the case of the locale segment is a `308`. A locale segment is strict: `/en_US/intro` is a page, not a locale.
- `ignoredPaths`: prefixes, matched ignoring case after the base path and the locale segment, never redirected (`"/api"` covers `/docs/api/health`, not `/docs/apis`). Static files (`/favicon.ico`, `/assets/app.js`, `/.well-known/...`) are skipped without being listed. A function decides alone.
- `trailingSlash`: whether redirect URLs end with a slash.
- `preferred`: the user's own choice, such as an account's language, from a function of the request and the Hono context (it may be async). It wins over the path, the cookie and `Accept-Language`, and a page in another locale redirects to it; `?lang=` is still checked first. One that throws, rejects or returns something other than a string is logged and ignored.

`serializeLocaleCookie(locale, options)` from `@typedintl/core` builds the `Set-Cookie` value for a response the middleware does not write (switching the locale from a form, signing out); `localeCookie(locale, options)` gives the same cookie as a name, value and attributes for Hono's `setCookie`. For any other server, `resolveLocaleRoute(request, config)` from `@typedintl/core/server` returns the locale, its source, the path the app's routes see, whether the path is ignored, and the redirect to send.

## 4. Typed problems

Handlers throw problems instead of building responses:

- `throw problems.problem("credits.not_found", { id })`: the code and its params are checked against the contract. A wrong code, a missing param or a param of the wrong type does not compile.
- `throw problems.validation(parsed.error.issues)`: Zod issues become `validation.failed` with one `errors[]` entry per field (`validation.format { format: "email" }`, `validation.min_length { min: 8, unit: "characters" }`).
- `throw problems.validation([problems.field("email", "auth.email_taken", { email })])` for a rule only the server can check.

`app.onError(problemHandler(problems))` turns any thrown problem into `application/problem+json`; an unknown error becomes `internal.unexpected` (500) without leaking its message. Every problem response carries `Content-Language` and a `Typedintl-Contract: <name>@<version>` header (`shop-api@1.0.0`), which clients compare with their own registry to report a skew. A response for `Accept-Language: de` looks like this:

```json
{
  "type": "https://errors.example.com/credits.not_found",
  "title": "Guthabenkonto nicht gefunden",
  "status": 404,
  "code": "credits.not_found",
  "params": { "id": "zed" },
  "retryable": false,
  "detail": "Wir haben das Guthabenkonto zed nicht gefunden."
}
```

The `code` and `params` never change with the locale: clients that use typedintl render their own copy from them (see the [error contract guide](Error-Contract#frontend)), and other clients can show the localized `title` and `detail`.

## 5. Emails and other text

```ts
// src/emails.ts
import emails from "#locales/emails";
import type { i18n } from "./i18n.ts";

/** Render a plain-text email in the recipient's locale (`i18n.forLocale(locale)`). */
export async function renderWelcomeEmail(
  intl: ReturnType<typeof i18n.forLocale>,
  name: string,
  credits: number,
) {
  const t = await intl.loadNamespace(emails);
  return {
    subject: t("welcome.subject", { name }),
    text: `${t("welcome.body", { name, credits })}\n\n${t("welcome.signature")}`,
  };
}
```

Render with the recipient's locale, not the current request's: call `renderWelcomeEmail(i18n.forLocale(user.locale), ...)` in a background job.

## Checks and tests

```ts
// test/app.test.ts
import assert from "node:assert/strict";
import { test } from "node:test";
import { app } from "../src/app.ts";

const get = (path: string, headers: Record<string, string> = {}) =>
  app.request(path, { headers });

test("detects the locale from Accept-Language and says so", async () => {
  const response = await get("/", {
    "Accept-Language": "de-DE,de;q=0.9,en;q=0.5",
  });
  assert.deepEqual(await response.json(), {
    locale: "de",
    message: "Hallo, Ada!",
  });
  assert.equal(response.headers.get("Content-Language"), "de");
  assert.match(response.headers.get("Vary") ?? "", /Accept-Language/);
  assert.equal(response.headers.get("Set-Cookie"), null); // nothing was chosen explicitly
});

test("?lang= wins and is remembered in a cookie", async () => {
  const response = await get("/?lang=de", { "Accept-Language": "en" });
  assert.equal(((await response.json()) as { locale: string }).locale, "de");
  assert.match(response.headers.get("Set-Cookie") ?? "", /^locale=de;/);
  const next = await get("/", { Cookie: "locale=de", "Accept-Language": "en" });
  assert.equal(((await next.json()) as { locale: string }).locale, "de");
});

test("falls back to the default locale", async () => {
  const response = await get("/", { "Accept-Language": "ja" });
  assert.equal(((await response.json()) as { locale: string }).locale, "en");
});

test("ICU plurals follow the locale", async () => {
  const response = await get("/api/cart?items=1", { "Accept-Language": "de" });
  assert.deepEqual(await response.json(), {
    summary: "1 Artikel in deinem Warenkorb",
  });
});

interface Problem {
  type: string;
  title: string;
  status: number;
  code: string;
  params?: Record<string, unknown>;
  detail?: string;
  errors?: { field: string; code: string; params?: Record<string, unknown> }[];
}

const post = (path: string, body: unknown, language: string) =>
  app.request(path, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Accept-Language": language,
    },
    body: JSON.stringify(body),
  });

async function problemOf(response: Response, status: number): Promise<Problem> {
  assert.equal(response.status, status);
  assert.match(
    response.headers.get("Content-Type") ?? "",
    /application\/problem\+json/,
  );
  assert.equal(response.headers.get("Typedintl-Contract"), "shop-api@1.0.0");
  return (await response.json()) as Problem;
}

test("Zod issues become typed validation problems", async () => {
  const response = await post(
    "/api/signup",
    { email: "nope", password: "short" },
    "de",
  );
  const body = await problemOf(response, 422);
  assert.equal(body.code, "validation.failed");
  assert.equal(body.title, "Validierung fehlgeschlagen");
  assert.equal(response.headers.get("Content-Language"), "de");
  assert.deepEqual(body.errors, [
    { field: "email", code: "validation.format", params: { format: "email" } },
    {
      field: "password",
      code: "validation.min_length",
      params: { min: 8, unit: "characters" },
    },
  ]);
});

test("a taken email is a field problem with typed params", async () => {
  const response = await post(
    "/api/signup",
    { email: "taken@example.com", password: "long-enough" },
    "en",
  );
  const body = await problemOf(response, 422);
  assert.equal(body.code, "validation.failed");
  assert.deepEqual(body.errors, [
    {
      field: "email",
      code: "auth.email_taken",
      params: { email: "taken@example.com" },
    },
  ]);
});

test("a thrown problem keeps its status, code and params", async () => {
  const body = await problemOf(await get("/api/credits/zed"), 404);
  assert.equal(body.code, "credits.not_found");
  assert.deepEqual(body.params, { id: "zed" });
  assert.equal(body.type, "https://errors.example.com/credits.not_found");
  assert.equal(body.title, "Credit account not found");
  assert.equal(body.detail, "We could not find credit account zed.");
});

test("the title and detail follow Accept-Language", async () => {
  const response = await get("/api/credits/zed", {
    "Accept-Language": "de-DE,de;q=0.9",
  });
  const body = await problemOf(response, 404);
  assert.equal(response.headers.get("Content-Language"), "de");
  assert.equal(body.code, "credits.not_found"); // the code never changes
  assert.equal(body.title, "Guthabenkonto nicht gefunden");
  assert.equal(body.detail, "Wir haben das Guthabenkonto zed nicht gefunden.");
});

test("integer params stay numbers on the wire and drive ICU plurals", async () => {
  const response = await app.request("/api/credits/ada/spend?amount=5", {
    method: "POST",
    headers: { "Accept-Language": "en" },
  });
  const body = await problemOf(response, 402);
  assert.equal(body.code, "credits.insufficient");
  assert.deepEqual(body.params, { required: 5, balance: 3 });
  assert.equal(body.detail, "You need 5 credits; you have 3.");
});

test("unsupported languages fall back to the default locale", async () => {
  const response = await get("/api/credits/zed", { "Accept-Language": "ja" });
  const body = await problemOf(response, 404);
  assert.equal(response.headers.get("Content-Language"), "en");
  assert.equal(body.title, "Credit account not found");
});

test("unknown routes are the request.not_found problem", async () => {
  const body = await problemOf(
    await get("/nope", { "Accept-Language": "en" }),
    404,
  );
  assert.equal(body.code, "request.not_found");
  assert.equal(body.detail, "We could not find what you were looking for.");
});

test("a successful spend returns data, not a problem", async () => {
  const response = await app.request("/api/credits/ada/spend?amount=1", {
    method: "POST",
  });
  assert.deepEqual(await response.json(), { id: "ada", balance: 2 });
});

test("emails render with the recipient locale", async () => {
  const response = await get("/emails/welcome?name=Lena", {
    "Accept-Language": "de",
  });
  const text = await response.text();
  assert.match(text, /^Willkommen bei Typed Shop, Lena/);
  assert.match(text, /3 Guthaben/);
});
```

`app.request()` runs the whole app without a socket, so locale behavior (headers, cookies, bodies) and problem responses (status, code, params, localized title) are cheap to test. Run the tests under the register hook too (`node --import @typedintl/cli/register --test`), so namespaces load in every locale. In CI, run `typedintl check --render-errors` (it also renders every error code in every locale with sample params), `tsc --noEmit` and the tests.

## Express and Fastify

The core is framework-independent: `detectLocale` takes a Web `Request`, and the intl instance is per request. Adapt the middleware to your framework.

### Express

Build a `Request` view of the incoming message for detection and keep the rest identical. `runWithLocale(locale, next)` keeps the locale for the async work started by later handlers.

```ts
// src/express-locale.ts
import { detectLocale, runWithLocale } from "@typedintl/core/server";
import { i18n } from "./i18n.ts";

// The parts of Express's request and response that this middleware uses.
interface ExpressRequest {
  originalUrl: string;
  get(name: string): string | undefined;
}
interface ExpressResponse {
  locals: Record<string, unknown>;
  vary(field: string): void;
  setHeader(name: string, value: string): void;
}

export function localeMiddleware(
  req: ExpressRequest,
  res: ExpressResponse,
  next: () => void,
) {
  const request = new Request(`http://localhost${req.originalUrl}`, {
    headers: {
      "accept-language": req.get("accept-language") ?? "",
      cookie: req.get("cookie") ?? "",
    },
  });
  const locale = detectLocale(request, {
    locales: i18n.locales,
    defaultLocale: i18n.defaultLocale,
    ignorePath: true,
  });
  res.locals["intl"] = i18n.forLocale(locale);
  res.vary("Accept-Language");
  res.vary("Cookie");
  res.setHeader("Content-Language", locale);
  runWithLocale(locale, next);
}
```

Handlers then read words with `await res.locals.intl.loadNamespace(common)`, as the Hono handlers do.

### Fastify

Do the same in an `onRequest` hook: detect from the raw headers, store the intl on `request`, set `Content-Language` and `Vary` on the reply, and call `runWithLocale(locale, done)` so later hooks and handlers run inside the scope.

## Common pitfalls

- **`setLocale` per request.** Calling `i18n.intl.setLocale` in a handler is a race between concurrent requests. Use `i18n.forLocale(locale)`.
- **Starting Node without the register hook.** `node src/server.ts` without `--import @typedintl/cli/register` gives each `#locales/...` import the main language only. Put the flag in every script that runs the app or its tests.
- **Missing `Vary`.** Without `Vary: Accept-Language, Cookie` a CDN may serve German to an English visitor.
- **Setting the cookie on every response.** Only persist an explicit choice (`?lang=`), otherwise a header-detected locale silently becomes sticky.
- **`sameSite: "None"` without `secure: true`.** Browsers reject that cookie, so the middleware throws when it is created.
- **Server messages in error bodies.** Throw problems from the contract; do not forward `error.message`. Unknown errors become `internal.unexpected` without their message.
