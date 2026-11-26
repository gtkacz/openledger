# Open Ledger — Design Spec

**Date:** 2026-08-04 · **Revised:** 2026-11-26 · **Status:** Approved

A personal finance copilot: syncs the owner's Brazilian bank data via Open Finance, categorizes every transaction, sends proactive alerts over messaging channels, and answers natural-language questions about spending with exact numbers.

## Decision log

| Decision | Choice | Rationale |
|---|---|---|
| Audience | Single user (the owner) | Fastest path to daily value; abstractions leave room to grow |
| Bank data | Pluggy via **Meu Pluggy** (now "Data Passport by Pluggy") free personal tier | Free, self-serve, no CNPJ, up to 5 connections, regulated Open Finance rails, signed webhooks |
| Pluggy client | Thin hand-written client: `httpx2` + pydantic models for the endpoints we call | The PyPI `pluggy-sdk` is community-maintained (one person's repo, regenerated weekly), not official; we call ~4 endpoints, and generated code would be thousands of lines to own for that |
| Channels | Telegram first, official WhatsApp Cloud API second | Telegram is free/instant and proves the `Channel` abstraction; WhatsApp needs Meta setup, a dedicated number, and utility templates — and Meta's terms leave it to Meta's sole discretion whether an AI-first bot is an "AI Provider" (allowed on Brazilian numbers since 2026-03-11, but with a per-message fee), so Telegram stays primary |
| Stack | Python 3.14 via uv (FastAPI, SQLAlchemy 2.1, APScheduler 3.11, httpx2, Anthropic SDK 2.x) | Matches owner tooling (uv/ruff/pyproject); strongest data + LLM ecosystem. Re-checked 2026-11-26: nothing changed in a way that argues for a different stack |
| Deployment | Small VPS, Docker, Caddy for TLS | Simplest reliable public HTTPS target for webhooks |
| Intelligence layer | Agent + typed read-only tools over SQLite, exact SQL rollups as context | Numbers exact by construction; injection-safe; mirrors Anthropic's internal analytics-agent pattern. PageIndex itself targets narrative documents, not tables — only its navigable-summary idea transfers |
| Agent model | **Claude Sonnet 5.5** (`claude-sonnet-5-5`) | Near-Opus agentic quality at half Opus 5.5's price; same price as Sonnet 5 with cheaper cache reads; swappable via `LLMProvider` config |
| Categorization model | Claude Haiku 5.5 (`claude-haiku-5-5`) | Enum-constrained classification is exactly its tier; ~10× cheaper than Haiku 4.5 |
| Agent hosting | Self-hosted loop on the Messages API (SDK tool runner), not Managed Agents | Every tool is a local read-only DB query; Managed Agents would add session-runtime billing and keep financial session history on Anthropic's side for no gain |
| v1 alerts | Budget pace, anomaly, weekly digest, subscription watch | All four requested |

## Research constraints worth remembering

- Meu Pluggy forbids commercial/multi-user use and caps at 5 connections; the commercial tier starts at R$2,500/mo. Bank consents are requested non-expiring, but a new consent backfills only ~12 months of history — older data enters via OFX/CSV import.
- The Meu Pluggy authorization layered over the bank consents **expires after one year** (`consentExpiresAt`), renews only by hand in the dashboard, and the `itemId` may change on renewal. Meu Pluggy items sync once per 24h and cannot be refreshed on demand; `GET /v2/items` returns 403, so item ids are stored locally. Client secrets are valid 180 days.
- Pluggy accounts created since June 2026 must use the cursor-paginated `/v2/transactions`; v1 is discontinued for them in December 2026. Direct (non-Open-Finance) PF connectors are being delisted.
- WhatsApp: service replies are billable since 2026-10-01 beyond 1,000 free per month (personal volume stays free); proactive messages outside the 24h window require pre-approved utility templates; the bot number cannot be a number already on WhatsApp (Coexistence covers only Business-app numbers onboarded through a Solution Partner). Users can hide phone numbers behind usernames, so identify them by the business-scoped `user_id`.
- Direct Open Finance participation requires a BCB-licensed institution — aggregator is the only sane path. Resolução Conjunta 21/2026 (in force 2026-10-26) tightens partner consents; its effect on Meu Pluggy personal use is unknown — watch it.
- Claude API: accounts created on or after 2026-08-31 reject replayed thinking blocks after any history edit (preserved thinking); API version `2026-10-21` rejects `temperature`/`top_p`/`top_k`.

---

## 1. Architecture

One Python service (Docker on the VPS, Caddy in front for TLS). SQLite in WAL mode is the only datastore. No vector DB, no queue, no second process.

```
            ┌────────────────────────── Channels (Channel ABC) ─────────────┐
            │   TelegramChannel (v1)   WhatsAppChannel (ph. 4)   CliChannel │
            └───────┬────────────────────────────────────────────▲─────────┘
         chat (webhook)                                          │ alerts + replies
                    ▼                                            │
        ┌───────────────────────┐                   ┌────────────┴────────────┐
        │  Agent (Claude)       │                   │  Rule engine (APSched)  │
        │  tool loop over       │                   │  BudgetPace · Anomaly   │
        │  typed read-only      │                   │  WeeklyDigest · SubWatch│
        │  query tools          │                   └────────────┬────────────┘
        └───────────┬───────────┘                                │ reads
                    │ bound params, read-only session            │
                    ▼                                            ▼
        ┌────────────────────────────────────────────────────────────────────┐
        │  Ledger: SQLite + SQLAlchemy repos + rollup views (semantic layer) │
        └───────────▲────────────────────────────────────────────────────────┘
                    │ normalize → dedupe → categorize
        ┌───────────┴────────────────────────────┐
        │  BankProvider ABC                      │
        │  PluggyProvider (webhooks + nightly)   │
        │  OfxImportProvider (file drop / tests) │
        └────────────────────────────────────────┘
```

**Ingest flow:** Pluggy webhook (HMAC-verified) → fetch new transactions (`/v2/transactions`, cursor) → normalize → dedupe (content hash) → categorization pipeline → store → on-ingest rules (anomaly/subscription) → insights → notifier → channel. A nightly full reconciliation sync catches missed webhooks.

**Chat flow:** channel webhook → parse → owner allowlist check → agent session (last 20 turns, as plain text) → Claude tool loop → reply. Every tool call is logged for auditability.

---

## 2. OOP abstractions

Each is an ABC with at least one v1 implementation and a clear seam for more; wiring happens in a single config-driven composition root.

| Abstraction | Contract (essence) | v1 implementations |
|---|---|---|
| `Channel` | `verify_webhook(req)`, `parse_incoming(req) -> IncomingMessage`, `send(OutgoingMessage)` | `TelegramChannel`, `CliChannel`; `WhatsAppChannel` in phase 4 |
| `BankProvider` | `list_accounts()`, `fetch_transactions(since)`, `handle_webhook(payload) -> SyncEvent` | `PluggyProvider`, `OfxImportProvider` |
| `LLMProvider` | `run_agent(system, history, tools) -> Reply`, `classify(items, schema) -> T` | `AnthropicProvider` |
| `Rule` | `schedule` (cron or on-ingest), `evaluate(ledger, now) -> list[Insight]` | `BudgetPaceRule`, `AnomalyRule`, `WeeklyDigestRule`, `SubscriptionWatchRule` |
| `AgentTool` | `name`, `description`, typed `input_schema`, `run(**params) -> ToolResult` | the seven tools in §4 |

`AnthropicProvider` hides all SDK specifics (the SDK's tool runner, prompt caching, model IDs) so the Anthropic dependency stays behind one interface. `PluggyProvider` calls the REST API directly with `httpx2` (auth, accounts, `/v2/transactions`, webhook payloads), validating responses into pydantic models at the boundary. If the endpoint set grows, generate only the models from Pluggy's OpenAPI spec (e.g. `datamodel-code-generator`) rather than a full client — either way the abstraction is unaffected.

Project layout (many small files, feature-first):

```
openledger/
  channels/    base.py telegram.py whatsapp.py cli.py
  banks/       base.py pluggy.py ofx.py
  ledger/      models.py repository.py rollups.py categorize.py
  agent/       agent.py prompts.py tools/*.py
  rules/       base.py engine.py budget_pace.py anomaly.py digest.py subscriptions.py
  llm/         base.py anthropic.py
  api/         app.py webhooks.py
  config.py    main.py
tests/         fixtures/ unit/ integration/
```

---

## 3. Domain model & categorization

**Tables:** `accounts`, `transactions` (amount as **integer centavos**, never floats; `provider_txn_id` plus content `dedupe_hash`), `categories` (~20 seeded top-level, extendable), `merchant_rules` (pattern → category, born from owner corrections), `budgets` (category × monthly limit), `insights` (rule, dedupe_key, payload, sent_at), `conversation_turns`, `sync_state`. Migrations via Alembic.

**Rollup views** (the PageIndex idea, done deterministically): month × category, month × merchant, weekday × category — plain SQL views, instant at this scale, correct by construction. The current-month snapshot is injected into the agent's context so common questions need zero tool calls.

**Categorization pipeline** (first match wins):
1. `merchant_rules` — owner corrections always win.
2. Pluggy's own category, mapped to our taxonomy via a static table.
3. LLM classification — Haiku 5.5 at effort `low`, batched, structured output (`messages.parse`) constrained to the taxonomy enum; the enum, not a sampling temperature, is what keeps labels stable.
4. Fallback `Uncategorized`, surfaced in the weekly digest for review.

Corrections close the loop: "that R$54 charge was groceries" → agent calls `recategorize_transaction` → a `merchant_rule` is created → future charges from that merchant auto-categorize.

---

## 4. Agent & query tools

**The invariant: the LLM never does arithmetic and never writes SQL.** It calls typed, parameterized, read-only tools; the database computes; the model phrases. This makes answers exact and prompt-injection-resistant (merchant names from bank feeds are untrusted text — they end up in bound parameters, never in query strings).

Tools (strict JSON schemas, ISO dates required, enum-constrained categories):

- `get_spending_summary(start, end, group_by: category|merchant|month|weekday, category?, merchant?)`
- `list_transactions(start, end, category?, merchant_contains?, min_amount?, max_amount?, limit≤50)`
- `compare_periods(period_a_start, period_a_end, period_b_start, period_b_end, category?)`
- `get_budget_status(month?)`
- `search_merchants(query)` — resolves fuzzy names to canonical ones so filters never miss
- `get_recurring_charges()`
- `recategorize_transaction(transaction_id, category)` — the **only** write tool, constrained to category changes

"Do I order more food on weekends?" → `get_spending_summary(group_by=weekday, category=food_delivery)` → exact answer with the numbers shown.

**Models & cost:** agent loop on **Claude Sonnet 5.5** with adaptive thinking (effort `low` for plain chat, `medium` for multi-step tool use); categorization on Haiku 5.5. System prompt + tool definitions are prompt-cached (1h TTL, because the owner's follow-ups arrive 5–60 minutes apart); the volatile month-snapshot is appended as a mid-conversation `system` message, never written into the top-level system prompt. Responses with `stop_reason: "refusal"` are handled explicitly. Realistic personal usage lands around **R$10–40/month**; the model is a one-line config swap (e.g. to Opus 5.5) via `LLMProvider`.

**History is append-only within a question, text-only across questions.** Thinking blocks live only inside one question's tool loop; `conversation_turns` stores plain text. Sonnet 5.5 rejects replayed thinking after any history edit, and both the 20-turn window and a rebuilt system prompt are edits.

The assistant mirrors the owner's language (pt-BR or English) and states the period/filters it used in each answer, so every number is traceable.

---

## 5. Rules & notifications

- **Engine:** APScheduler inside the same process. Each `Rule` declares its own schedule; `AnomalyRule` and `SubscriptionWatchRule` also run on-ingest.
- **BudgetPaceRule** (daily 08:00): projects month-end spend per budgeted category from pace-to-date; alerts at 80% consumed or projected overrun.
- **AnomalyRule** (on-ingest + daily): flags charges far outside that merchant/category's trailing 90-day pattern (≈3σ), duplicate charges, and category spikes. Works from day one, no budgets needed.
- **WeeklyDigestRule** (Sunday 19:00): totals, top categories, movers vs last week, upcoming recurring charges, uncategorized items to review. Numbers computed in SQL; the LLM writes the short narrative around them.
- **SubscriptionWatchRule** (daily): detects recurring charges by (merchant, amount, cadence); alerts on new subscriptions and price increases.
- **Sync health:** warns ahead of the Meu Pluggy authorization's `consentExpiresAt` and when a sync fails, because an expired authorization stops data silently.
- **Dedupe:** `insights` table keyed by (rule, dedupe_key) so an alert fires once per event (e.g. once per category-month threshold crossing).
- **Channel constraint:** proactive WhatsApp pushes outside the 24h window need pre-approved utility templates; Telegram has no such rule. The `Channel` interface exposes this so the notifier renders template-shaped or freeform per channel.

---

## 6. Security & privacy

- Secrets (Anthropic key, Pluggy credentials, bot tokens) in `.env` via pydantic-settings; never in the repo. The Pluggy client secret expires every 180 days.
- Webhook authenticity enforced per channel: Telegram secret-token header, Meta HMAC (`X-Hub-Signature-256`), Pluggy HMAC (`X-Pluggy-Signature`, 5-minute replay window, constant-time compare). If the personal tier lacks signing, fall back to Pluggy's IP allowlist.
- Hard owner allowlist: messages from any chat id (Telegram) or `user_id` (WhatsApp) other than the owner's are dropped before touching the agent.
- Agent tools run on a read-only DB session with bound parameters; transaction descriptions are treated as untrusted data in the prompt (injection defense in depth).
- Data leaves the VPS only to Pluggy (regulated), Anthropic (transaction snippets in context), and the messaging provider. Logs carry transaction ids, never descriptions or amounts.
- Nightly `sqlite3 .backup` to an off-box target (phase 3).
- Supply chain: every dependency runs in the process that holds all secrets and the ledger, so the dependency set stays minimal — no package for what a few dozen reviewed lines can do (hence the hand-written Pluggy client). `uv.lock` (with hashes) is committed, Docker and CI install with `uv sync --locked`, and upgrades are deliberate, reviewed changes rather than automatic.

---

## 7. Testing & verification

- **Fixture ledger:** ~500 synthetic transactions loaded through `OfxImportProvider` — doubles as proof of the provider abstraction.
- **Unit:** each `Rule` against golden insights; categorization precedence; every `AgentTool` asserted against exact expected numbers from the fixture DB; channel parsers against recorded webhook payloads.
- **Agent loop:** `FakeLLMProvider` with scripted tool calls — deterministic, no network.
- **Integration:** Pluggy sandbox recorded as cassettes, replayed offline with respx. `httpx2.alias_httpx()` runs in an early pytest plugin; without it respx silently misses httpx2 traffic and the tests pass while checking nothing.
- **Eval-lite:** a YAML set of NL question → expected tool call → expected number, runnable on demand against the real model.
- ruff + pyright (`ty` is still beta); ~80% coverage focused on business logic.

---

## 8. Phasing

1. **Walking skeleton:** repo scaffold, SQLite schema + migrations, OFX import, categorization, `CliChannel`, agent with core tools — a working assistant in the terminal.
2. **Live data + Telegram:** Pluggy sandbox → Meu Pluggy real accounts, webhook + nightly sync, `TelegramChannel` — the assistant in your pocket.
3. **Proactive brain:** budgets, the four rules, insight dedupe, digest.
4. **WhatsApp:** Meta business setup, dedicated number, utility templates, `WhatsAppChannel`.

Each phase ends with something the owner uses daily. Detailed tasks live in the implementation plan (written next, separately).
