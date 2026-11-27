<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="100%" alt="AgentBuff Co-Founder. An AI co-founder for Indonesian small businesses, where every financial number comes from tested code."></picture>

<p align="center"><a href="#getting-started">Getting started</a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a></p>

## Overview

AgentBuff Co-Founder is an installable web app in Bahasa Indonesia for solopreneurs and small businesses (UMKM). It takes a raw business idea through market validation, a business plan with a financial model, a brand kit, and a proposal and pitch deck.

Many AI business tools let a language model write the numbers. Here the model may only propose assumptions and text. Every financial figure, from HPP and break-even to NPV and IRR, and the 0 to 100 validation score are computed by deterministic code with unit tests.

Users bring their own Gemini or OpenAI key, which is stored with envelope encryption. The same engine is open to AI agents through an MCP endpoint with scoped tokens, so an agent gets the same numbers as the web app.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/features-dark.svg"><img src="docs/readme/features-light.svg" width="100%" alt="What AgentBuff Co-Founder does: Deterministic financial engine, Validation score in code, Grounded market research, Plan with three scenarios, Brand Forge, Proposal and pitch deck, MCP endpoint for agents, Your own key, encrypted."></picture>

## Why it exists

AgentBuff Co-Founder is a web app for Indonesian solopreneurs and small businesses (UMKM) who have an idea but no business background. In Bahasa Indonesia it walks them through four steps: validate the idea, build a business plan with a financial model, shape a brand, and produce a proposal and a pitch deck. Every number comes from a deterministic engine, the AI writes text with the user's own Gemini or OpenAI key, and AI agents can use the same engine through MCP. Nugraha Labib Mujaddid designed and built it as part of the AgentBuff suite.

A first-time founder usually starts from a spreadsheet template or a chat with a general AI assistant. Templates assume the user already knows terms such as HPP, BEP or payback. A chat assistant will produce margins, break-even points and market sizes that look precise but are not calculated from anything.

For a small business a wrong number has a real cost: a price that never covers fixed costs, or capital that runs out before break-even. Market claims without a source are hard to check, and a proposal, a deck and a plan written separately rarely show the same figures.

Co-Founder keeps the model away from the arithmetic. The model proposes assumptions and writes the narrative; tested code computes the financials and the validation score, and the documents bind those exact numbers.

| Who | What they do with it |
| --- | --- |
| **Solopreneur or UMKM owner** | Signs in with Google, gives a short profile and an idea, then validates it, builds the plan, brand and documents with their own AI key. |
| **Founder testing numbers** | Uses the financial calculator and the validation score tool, which need no AI key, to see whether an idea can break even. |
| **The founder's AI agent** | Connects to the MCP endpoint with a token to list projects, calculate financials and scenarios, and with a write token create projects or generate plans. |
| **Self-hosting developer** | Runs the app in memory on a laptop, then adds PostgreSQL, Redis, S3 storage, Google OAuth and model overrides through environment variables. |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/before-after-dark.svg"><img src="docs/readme/before-after-light.svg" width="100%" alt="Before and after"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/journey-dark.svg"><img src="docs/readme/journey-light.svg" width="100%" alt="How it works, step by step"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/value-dark.svg"><img src="docs/readme/value-light.svg" width="100%" alt="What it changes"></picture>

## Tour

### 1. First visit

The landing page explains the four-step path and the two promises behind it: numbers computed by code and sources that can be clicked. One primary action signs the visitor in with Google.

- Trust strip: deterministic numbers, clickable sources, Bahasa Indonesia with a glossary, installable PWA.
- The four steps: Validasi Ide, Business Planner, Brand Forge, Deck & Docs.
- A section explains bring your own key: AI runs on the user's own Gemini or OpenAI key.

<img src="docs/readme/screens/01-landing.jpg" width="100%" alt="Landing page with the Google sign-in.">

<sub>Landing page with the Google sign-in.</sub>

<p><img src="docs/readme/screens/02-landing-how-it-works.jpg" width="100%" alt="The four-step path and the bring your own key section."></p>

<sub>The four-step path and the bring your own key section.</sub>

### 2. Onboarding

A three-step wizard built for a phone: a short profile, the idea, and an optional AI key. The idea becomes the first project, and the key step can be skipped and done later in settings.

- Profile chips for sector, stage, main goal and budget band.
- The idea text creates a project right away.
- A pasted key is validated against the provider before it is stored encrypted.
- The ChatGPT login option carries its own risk warning and only works on a local install.

<img src="docs/readme/screens/03-onboarding-phone.jpg" width="100%" alt="Phone screens: sign-in, profile, idea and the key step, with an invented user and idea.">

<sub>Phone screens: sign-in, profile, idea and the key step, with an invented user and idea.</sub>

### 3. Dashboard and project workspace

The dashboard lists the user's projects and starts new ones from a sentence. A project page holds the four steps in order, each inheriting the previous one, with a banner when no AI key is linked yet.

- Projects carry a status from draft to complete.
- The plan form takes price, variable and fixed costs, capital, volume, growth and horizon.
- With a key, numbers can be pre-filled from a price list or receipt sent as PDF or photo, then edited.
- When the research changes, the plan is flagged as needing an update instead of being overwritten.

<img src="docs/readme/screens/04-dashboard.jpg" width="100%" alt="Dashboard with three invented projects: a home bakery, a laundry service and a thrift shop.">

<sub>Dashboard with three invented projects: a home bakery, a laundry service and a thrift shop.</sub>

<p><img src="docs/readme/screens/05-project-workspace.jpg" width="100%" alt="Project workspace for the bakery, with the plan inputs filled and no key linked."></p>

<sub>Project workspace for the bakery, with the plan inputs filled and no key linked.</sub>

### 4. Financial calculator

The calculator calls the same engine as the plan and the MCP tool, and works without an AI key. It shows unit economics, break-even, capital, payback and ROI, a cash-flow chart, three scenarios and the monthly projection.

- Pessimistic, realistic and optimistic cases adjust volume, growth and costs by fixed rules.
- The engine returns warnings in plain language when an input looks wrong.
- Jargon is underlined; tapping a term opens a short definition with an example.
- Results are labelled as estimates from the user's assumptions, not financial advice.

<img src="docs/readme/screens/06-calculator.jpg" width="100%" alt="Invented inputs for a home bakery: break-even 682 units a month, payback 17 months.">

<sub>Invented inputs for a home bakery: break-even 682 units a month, payback 17 months.</sub>

<p><img src="docs/readme/screens/07-calculator-scenarios.jpg" width="49%" alt="Cash-flow chart, the three scenarios and the monthly projection."> <img src="docs/readme/screens/08-glossary.jpg" width="49%" alt="Glossary popover for BEP."></p>

<sub>Left: Cash-flow chart, the three scenarios and the monthly projection. · Right: Glossary popover for BEP.</sub>

### 5. Idea validation

The validation score is computed from four signals and a regulatory penalty with fixed weights. In a project the signals come from grounded research with the user's key; this page lets anyone move the sliders and see how the score reacts.

- Weights: demand 35, margin 30, competition 20, differentiation 15, minus any regulatory penalty.
- Bands: 70 and above Go, 45 to 69 Refine, below 45 Reconsider.
- In the project flow, a research run shows live stages and a report with competitors, price range, risks and clickable sources.

<img src="docs/readme/screens/09-validation-score.jpg" width="100%" alt="Signals set for the invented bakery give 51 out of 100, Refine.">

<sub>Signals set for the invented bakery give 51 out of 100, Refine.</sub>

### 6. Brand Forge and documents

Brand Forge turns the validated plan into positioning, names, taglines, tone and visual tokens; the palette is derived in code from one proposed primary colour. Deck & Docs builds an A4 proposal or a 16:9 pitch deck from fixed templates.

- Moodboard and logo concepts use the image model of the user's provider.
- The model fills text slots only; the server escapes them and binds every number from the engine.
- Documents open in the browser for printing, or as a PDF through headless Chromium when installed.
- Without a key, these pages show their structure and lock the generate actions.

<img src="docs/readme/screens/10-brand-forge.jpg" width="100%" alt="Brand Forge studio without a key: example names, palette and type, generation locked.">

<sub>Brand Forge studio without a key: example names, palette and type, generation locked.</sub>

<p><img src="docs/readme/screens/11-deck-docs.jpg" width="100%" alt="Deck & Docs: proposal sections and template choice."></p>

<sub>Deck & Docs: proposal sections and template choice.</sub>

### 7. Settings and data rights

Settings shows the signed-in account, the linked AI keys and their health, AI usage, agent tokens, and the user's data rights under Indonesia's personal data law (UU PDP).

- Add or replace a Gemini or OpenAI key; it is validated, encrypted and never shown again.
- Usage counts per operation for the user's own key.
- Download all personal data as JSON, or delete the account and its data.

<img src="docs/readme/screens/12-settings-keys.jpg" width="100%" alt="Settings with no key linked, for the local demo account.">

<sub>Settings with no key linked, for the local demo account.</sub>

### 8. Agent gateway (MCP)

Users create tokens for AI agents in settings, read-only or read and write. An agent calls JSON-RPC at /api/mcp and gets the same services and numbers as the web app.

- Tools: create, list and get projects; calculate financials and scenarios; validate an idea; generate a brand kit, a document or a business plan.
- A token is shown once and stored as a SHA-256 hash with a short prefix.
- Each tool needs a read or write scope, and every call is written to an audit log.
- MCP clients can also register through the built-in OAuth 2.1 server with PKCE.

<img src="docs/readme/screens/13-settings-mcp.jpg" width="100%" alt="Two demo tokens, one read-only; the new token value is masked.">

<sub>Two demo tokens, one read-only; the new token value is masked.</sub>

<p><img src="docs/readme/screens/14-mcp-calls.jpg" width="100%" alt="Figure from real calls on the local run: tools/list, calculate_financials, and a write tool refused for a read-only token."></p>

<sub>Figure from real calls on the local run: tools/list, calculate_financials, and a write tool refused for a read-only token.</sub>

## How it is built

Co-Founder is a Next.js 16 App Router app in TypeScript. Business logic lives in services over pure engines in src/server; the web pages and API routes and the MCP endpoint are thin adapters over the same services. One runtime object (src/server/runtime.ts) wires repositories, the credential store, the AI provider registry, storage, the job queue and the MCP gateway, and chooses in-memory or Prisma repositories from DATABASE_URL.

The deterministic core has no I/O: the financial engine (finance math, loans, growth models, scenarios), the validation score and its signal derivation, and the brand palette are plain functions. Language models sit behind one LLMProvider interface with Gemini, OpenAI and Codex adapters. A registry picks a provider by capability with fallback, and model IDs live only in model-routing.ts.

Optional infrastructure sits behind seams with a default that works on a laptop: object storage on local disk or S3, a job queue in memory or on Redis with BullMQ, PDF through Puppeteer when Chromium is present and through the browser's print otherwise, and a master key from KMS or from the environment.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img src="docs/readme/architecture-light.svg" width="100%" alt="How AgentBuff Co-Founder is built."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/data-model-dark.svg"><img src="docs/readme/data-model-light.svg" width="100%" alt="Data model"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-1-dark.svg"><img src="docs/readme/flow-1-light.svg" width="100%" alt="Validating an idea"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-2-dark.svg"><img src="docs/readme/flow-2-light.svg" width="100%" alt="Building the plan"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-3-dark.svg"><img src="docs/readme/flow-3-light.svg" width="100%" alt="Linking an AI key"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-4-dark.svg"><img src="docs/readme/flow-4-light.svg" width="100%" alt="An agent calls a tool"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-5-dark.svg"><img src="docs/readme/flow-5-light.svg" width="100%" alt="Making a document"></picture>

### Security

- Provider keys use envelope encryption: AES-256-GCM per secret, with the data key wrapped by a master key that can be held in KMS.
- With NODE_ENV=production the server will not start without a session secret of 16 characters or more and a master key.
- MCP tokens are shown once and stored as SHA-256 hashes; each tool declares a read or write scope that the dispatcher enforces.
- State-changing routes reject cross-origin requests, and sensitive routes also cap body size and apply rate limits.
- Model output is validated against JSON schemas before use, and grounded or imported text is wrapped as data to resist prompt injection.
- Security headers include a content security policy, X-Frame-Options DENY and a strict referrer policy.
- Users can export all their data as JSON or delete their account, and the service worker never caches API responses or signed-in pages.

### Decisions

| Decision | Why |
| --- | --- |
| The model proposes, code computes | Numbers decide whether a business can work. Pure, tested functions make them reproducible and auditable; the model only proposes assumptions and writes text. |
| Bring your own key | The app needs no AI key or AI budget of its own. Users pay or use the free tier of their own provider, and keys are stored encrypted. |
| One engine, several adapters | The web app and the MCP endpoint call the same services, so an agent gets the same numbers without duplicated logic. |
| Template-constrained documents | The model fills text slots and the server owns the markup, so output cannot inject HTML and every figure matches the plan. |
| In memory by default | Anyone can run it on a laptop with no database; the same interfaces switch to PostgreSQL, Redis and S3 through environment variables. |
| Model IDs in one file | AI vendors rename and retire models often; a change is a config edit, and each task can be overridden by an environment variable. |
| Bahasa Indonesia with a glossary | The target users have no business background, so terms like HPP and BEP open a plain definition with an example. |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stack-dark.svg"><img src="docs/readme/stack-light.svg" width="100%" alt="AgentBuff Co-Founder stack."></picture>

### Highlights

- Coverage on the financial and research engines is gated at 100% in the Vitest config, and 331 tests pass.
- Model IDs live in one routing file and can be overridden per task with environment variables.
- In production the server refuses to start without a session secret and an encryption key, so no development defaults reach a deploy.
- Source links from the model are reduced to absolute http(s) URLs before any page renders them.
- The service worker never caches API responses or signed-in pages, and is cleared on sign-out.

## Getting started

AgentBuff Co-Founder is a Next.js 16 app. It runs on one machine with no database: data is kept in memory and is lost when the server stops. PostgreSQL, Redis, S3 storage and a Chromium PDF worker are optional and switch on through environment variables.

## What you need

- Node.js 20 or newer and pnpm (the repo ships a `pnpm-lock.yaml` and an `.npmrc` with `node-linker=hoisted`).
- A Google OAuth client (free) to sign in. Every page behind the dashboard needs a Google login. Without one you can still open the landing page, the financial calculator (`/calculator`) and the validation score tool (`/research`).
- For the AI steps (research, plan narrative, brand, documents): your own Gemini or OpenAI API key, pasted in the app. The app has no AI key of its own.
- Optional: Chromium for server-side PDF export, PostgreSQL, Redis, an S3-compatible bucket.

## Run it locally

```bash
git clone https://github.com/nugrahalabib/AgentBuff-Co-Founder.git
cd AgentBuff-Co-Founder
pnpm install
pnpm exec prisma generate     # needed even without a database, see the note below
cp .env.example .env.local    # then fill in the values described below
pnpm dev                      # http://localhost:1717
```

`prisma generate` matters: the server imports the Prisma client at startup even in memory mode, and a fresh install leaves it ungenerated. Without this step the signed-in pages, `pnpm typecheck` and one integration test fail.

### Environment variables

Names only. All are optional in development; `.env.example` has comments for each.

| Purpose | Variables |
| --- | --- |
| Sign-in (Auth.js, Google) | `AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| Encryption of users' AI keys | `BYOK_MASTER_KEY_BASE64` (32 random bytes, base64), or KMS: `BYOK_KMS_KEY_ID`, `BYOK_KEK_CIPHERTEXT_B64`, `BYOK_KMS_REGION`, `AWS_REGION`, `AWS_KMS_ENDPOINT` |
| Database (PostgreSQL via Prisma) | `DATABASE_URL` (unset means in memory) |
| Job queue | `REDIS_URL` (unset means an in-memory queue) |
| File storage | `STORAGE_DIR` (default `./.data/storage`), or `STORAGE_S3_BUCKET`, `STORAGE_S3_REGION`, `STORAGE_S3_ENDPOINT`, `STORAGE_S3_ACCESS_KEY_ID`, `STORAGE_S3_SECRET_ACCESS_KEY`, `STORAGE_S3_URL_TTL` |
| AI routing | `GEMINI_API_REVISION`, and per-task model overrides `MODEL_<TASK>_<PROVIDER>` (see `src/lib/ai/model-routing.ts`) |
| ChatGPT login option | `CODEX_LOGIN_DISABLED` |
| Prisma scripts | `ENV_FILE` (which file `scripts/with-env.mjs` loads, default `.env.local`) |

In development the app falls back to a built-in session secret and a random encryption key per restart. With `NODE_ENV=production` it refuses to start unless `AUTH_SECRET` (16 characters or more) and either `BYOK_MASTER_KEY_BASE64` or the KMS pair are set.

Google OAuth: create a Web application client and add `http://localhost:1717/api/auth/callback/google` as an authorized redirect URI (details in `docs/AUTH-SETUP.md`).

### Optional pieces

- **Server-side PDF.** The "Unduh PDF" route uses Puppeteer. pnpm does not run Puppeteer's browser download (it is not in `onlyBuiltDependencies`), so install one with `pnpm exec puppeteer browsers install chrome`. Without it, "Buka & Cetak" plus the browser's print to PDF still works.
- **PostgreSQL.** Set `DATABASE_URL`, then apply the versioned migrations with `pnpm db:deploy` (or `pnpm db:migrate` while changing the schema). Do not use `prisma db push` on a database with data. See `docs/INFRA-SETUP.md`.
- **Login with ChatGPT (Codex).** This option only works when the app runs on the same computer as the browser, because the OAuth client accepts only the `localhost:1455` callback. The app itself warns that it uses your ChatGPT session outside OpenAI's API terms; set `CODEX_LOGIN_DISABLED=1` on any shared deployment.

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Next.js dev server on port 1717 |
| `pnpm build` / `pnpm start` | Production build, then serve on port 1717 |
| `pnpm test` | Vitest: unit, contract and integration tests |
| `pnpm test:cov` | Tests with coverage; the financial and research engines are gated at 100% |
| `pnpm typecheck` | `tsc --noEmit` (strict) |
| `pnpm lint` | Calls `next lint`, which Next.js 16 no longer has, so it fails; there is no ESLint config in the repo |
| `pnpm db:migrate` / `db:deploy` / `db:status` | Prisma migrations, with `.env.local` loaded by `scripts/with-env.mjs` |

## Connect an AI agent (MCP)

Sign in, open **Pengaturan**, create a token under **Agent Gateway (MCP)** (tick read-only if the agent should not create or change anything), and point an MCP client at:

```
POST http://localhost:1717/api/mcp
Authorization: Bearer <token>
```

The endpoint speaks JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`, resources and prompts). `agentbuff.calculate_financials` and `agentbuff.compute_scenarios` need no AI key.

## What was run for this page

On 26 Nov 2026, in a copy of the repo with no `.env` from the owner: `pnpm install --frozen-lockfile`, `pnpm test`, `pnpm exec prisma generate`, `pnpm typecheck`, and `next dev` on a local port with a locally generated `AUTH_SECRET` and `BYOK_MASTER_KEY_BASE64`, no database and no AI key. Before `prisma generate`, 325 tests passed and the MCP route integration test file failed to load; after it, `pnpm typecheck` was clean and `pnpm test` passed 331 tests in 43 files. Sign-in for the screenshots used a session cookie made locally with the same secret, since no Google client was configured. No AI provider was called.

## Project structure

```
src/
  app/                  Pages (landing, onboarding, dashboard, project, calculator, research,
                        brand, docs, pengaturan) and API route handlers (api/*, .well-known/*)
  server/
    engine/financial/   Deterministic financial engine (projections, BEP, NPV, IRR, loans, scenarios)
    engine/research/    Deterministic validation score and signal derivation
    engine/brand/       Deterministic colour palette
    services/           Project, research, planner, brand, docs, credential, account, usage
    mcp/                MCP tool registry, JSON-RPC dispatcher, tokens, resources, prompts
    oauth/              OAuth 2.1 authorization server for MCP clients (PKCE, client registration)
    docs/               Proposal and deck templates, schemas, PDF renderer
    db/  domain/        Prisma repositories and the in-memory domain model
    jobs/  storage/     Job queue (memory or Redis) and object storage (disk or S3)
  lib/
    ai/                 Provider layer: Gemini, OpenAI and Codex adapters, model routing, URL and prompt safety
    crypto/             Envelope encryption for users' keys (AES-256-GCM, optional KMS)
    html/               HTML escaping for document templates
  ui/                   Shared components (header, glossary, chart, buttons)
prisma/                 Schema (12 models) and the baseline migration
tests/                  unit/, contract/providers/, integration/
docs/                   PRD, implementation status, running, auth, infra and security notes
public/                 PWA manifest, service worker, icons
.claude/                Agent instructions and skills used while building
```

## License

MIT. Copyright (c) 2026 Nugraha Labib Mujaddid and AgentBuff. Financial results are estimates from your own assumptions, not financial advice.

---

<sub>Made by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib) · [nugrahalabib.com](https://nugrahalabib.com) · [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com)</sub>

## Related

- [Presentation Skills](https://github.com/nugrahalabib/AgentBuff-Presentation-Skills)
- [FinFreedom](https://github.com/nugrahalabib/FinFreedom)
- [AgentBuff](https://github.com/nugrahalabib/agentbuff-showcase)
- [All my work on GitHub](https://github.com/nugrahalabib)
