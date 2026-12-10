# mskit-trade — Foreign Trade Customer Development Plugin

A **Qoder plugin** that turns Qoder into a foreign trade customer development workspace. It bundles eight specialist subagents, nine skills, plugin-level instructions (`qoder.md`) and one MCP connector. Together they cover the full loop: our company profile → overseas lead mining → background investigation and buyer profiling → personalized four-part development letters → workbench ingestion with data-quality audits → follow-up cadence waves with bounce governance → client / regional intelligence reports.

It also handles the two kinds of xlsx exported by Teyi Consulting — **company lists** (many companies + public corporate emails: background checks, fit notification, public-email outreach, workbench ingestion) and **contact lists** (one company + many contacts: pull company data from the workbench, insert contacts, write role-tailored letters). The two executors are chained into a pipeline through `mskit-mcp-server`.

## Basic Information

| Item | Value |
|----|----|
| Identifier (`name`) | `mskit-trade` |
| Type | Qoder plugin (skills + subagents + MCP + project instructions) |
| Manifest | `.qoder-plugin/plugin.json` |
| Host | Qoder / Qoder CN (IDE and CLI) |
| Lead subagent | `mskit-trade-lead` |
| Version | 2.1.0 |
| Author | Martin Liu <mutian_xiangcai@outlook.com> |
| License | MIT |
## Signature Rule (hard rule)

Before drafting any email (including follow-ups, templates and outreach letters), call MCP `get-app-data` with `key: "email-signature"`, `raw: true`. If `enabled: true` and `html` is non-empty, the workbench appends the signature at send time — write the body WITHOUT any signature block (no "Best regards" line, no name/company/contact footer, no `<!--mskit-signature-->` marker). If it is not enabled (or the key is absent / `html` empty), STOP: do not draft or send a letter, do not write a manual signature; show the red status line and ask the user to enable the signature in the workbench settings first. An unsigned email is no longer allowed.

Every drafted email MUST be displayed in the chat in full (subject, recipient, complete body) — never a summary or a claim that it was written — followed immediately by exactly one status line: green text with a green checkmark `<span style="color:green">✅ 后台签名：已启用（工作台发信时自动追加签名，正文不含签名块）</span>` when enabled; red text `<span style="color:red">❌ 后台签名：未启用 — 请先在后台设置中启用签名后再写信/发信</span>` when not enabled. Never invent or manually write a signature, and never merely state in chat that the signature was handled. Never read or write a local signature file.
## Installation (Qoder)

1. **Package** — Qoder installs plugins from a directory or a `.zip`. For a zip, the **zip root must be the plugin root**: `.qoder-plugin/plugin.json` must sit directly at the top level, with no extra outer folder. Keep the package under 20 MB and exclude `.git/`, `.workbuddy/`, `.DS_Store`, `__pycache__/`, `node_modules/` and any file containing real credentials.
2. **Install** — from the IDE use `/plugins install <path-or-zip>` (or the Extensions / Plugins browser → install from local directory); from the CLI use `qodercn plugins install <path-or-zip>`. For quick debugging, start Qoder with `--plugin-dir <path>` instead of installing.
3. **Enable** — `/plugins enable mskit-trade` (CLI: `qodercn plugins enable mskit-trade`), then reload plugins / restart the client. Validate a package with `qodercn plugins validate <path>`.
4. **Configure the connector** — `.mcp.json` declares `mskit-mcp-server` with a placeholder URL `http://localhost/mcp`. Start your mskit workbench server and point it at the real endpoint (edit the plugin's `.mcp.json` or override the same-named server in `~/.qoder-cn/settings.json` / `~/.qoder/settings.json`), then run `/mcp reload`. See [CONNECTORS.md](./CONNECTORS.md).
5. **Prerequisites** — a valid **user company profile** is mandatory and must exist in workbench AppData `user-profile` (MCP-only; no local `profile/` fallback); without it the plugin refuses to work. Also required: the workbench MCP endpoint (for ingestion, profile/template reads, email sending and follow-up), with SMTP settings configured in the workbench settings page; Python (`openpyxl` / `pandas`) or the Qoder Excel plugin for reading Teyi xlsx. See [CONNECTORS.md](./CONNECTORS.md) for the full dependency list.

> Qoder CN uses `~/.qoder-cn/` for user-level configuration; the international build uses `~/.qoder/`. Subagents can also be placed manually at `<project>/.qoder/agents/` or `~/.qoder-cn/agents/` if you only need the roles without installing the plugin.

## How It Works in Qoder

- `qoder.md` is the plugin-level project-instructions file. On clients that support it, Qoder injects it as the core system prompt when the plugin is active; it defines the orchestrator persona, the workflow SOP and the guardrails. Subagents and skills remain usable even if a client ignores this file.
- The **main agent orchestrates** the eight specialist subagents via Qoder's subagent mechanism (the Agent tool, or `/<agent-name>` for manual triggering). `plugin.json`'s `settings.agent` nominates `mskit-trade-lead` as the default agent on clients that honor it; otherwise trigger it manually with `/mskit-trade-lead` or just describe the task in natural language.
- Each subagent returns its deliverable as its **subagent result** to the orchestrating agent, which relays it verbatim to the next phase and compiles the final answer. There is no team object and no message-passing channel between subagents — they never call one another directly.
- Nine skills load automatically by their `SKILL.md` descriptions; subagents preload the ones they need via the `skills` frontmatter field.
- MCP tool names are discovered from the schema actually exposed at runtime, never hardcoded. If the connector is missing, state so honestly and never fabricate a successful injection or pull.

## Profile Gate — Refuse to Work Without a User Profile

The plugin has a hard gate in `qoder.md`, the Lead subagent, every specialist subagent and every downstream skill. Before any work, it checks the user's own company profile **only via MCP** `get-app-data` (`key: "user-profile"`, `raw: true`). There is no local file fallback: never read, create or write `profile/profile.md` or a `profile/` directory in any project. MCP unavailable, an absent/empty key, or an unfilled template skeleton is not a valid profile.

- **No valid profile → the plugin refuses to work.** No lead sourcing, scoring, letter writing/sending, workbench ingestion, CRM sync or report compilation. The only permitted action is `mskit-trade-profile`, and only after the user provides company materials and explicitly asks to create the profile. The plugin never auto-generates a profile from nothing.
- After the profile is written to AppData `user-profile` via MCP `upsert-app-data` and read back to confirm, the gate is re-checked and normal work resumes.

## Team Composition (Subagents)

| Role | Subagent `name` | Responsibilities |
|------|----------|------|
| Customer Development Director (Lead) | `mskit-trade-lead` | Task orchestration, information relay, result compilation; runs Phase 0 and Step 5 |
| Outreach Writer | `mskit-trade-mail-agent` | Personalized development letters and follow-up sequences - English only |
| Regional Client Explorer | `mskit-trade-scout-agent` | Search / refresh overseas buyer leads by industry, region and size |
| Client Background Reporter | `mskit-trade-report-agent` | Background checks, buyer profiles, priority scoring, client / regional sourcing reports |
| Teyi Company List Executive | `mskit-trade-company-agent` | Teyi xlsx **company lists**: background-check each company, notify whether they qualify, send letters to public emails, insert company data into `mskit-mcp-server` |
| Teyi Contact List Executive | `mskit-trade-contact-agent` | Teyi xlsx **contact lists**: pull company records / public emails from `mskit-mcp-server`, insert contacts, write role-tailored letters, send when requested |
| Workbench Data Officer | `mskit-trade-workbench-agent` | Idempotent ingestion, state/coordinate enrichment, new-country setup, report registration, read-only audits |
| Follow-up Cadence Manager | `mskit-trade-followup-agent` | Email history, due-list decisions (D0 → D+2 → 4.x), stage-appropriate follow-ups, bounce governance, devStatus advancement |

## Built-in Skills

- `mskit-trade-search`: Overseas customer lead search — provides `references/country-lead-report-template.md` for country/地区 reports (with the 17-column CSV-ready ingestion table) when lead lists are aggregated
- `mskit-trade-report`: Overseas buyer background investigation — provides `references/company-background-report-template.md` for individual 背调报告; country/地区 reports use the template in `mskit-trade-search/references/`
- `mskit-trade-profile`: **Our own company profile** — built from user prompts, company introduction, product catalog and website; written **only** to workbench AppData `user-profile` via MCP `upsert-app-data` (no `profile/` directory) — downstream reads are MCP-only (`get-app-data`)
- `mskit-trade-send`: **Email sending and follow-up (MCP-only)** — uses `send-email` (dryRun check first, then send), `get-mail-conversations` / `query-emails` / `mark-email` for replies and bounces; SMTP settings live in AppData `smtp-settings`, never in a local `config/` directory
- `mskit-trade-template`: **Email template generation** — saves reusable templates to the workbench backend (AppData `email-templates`, via `upsert-app-data`); fetched back via `get-app-data`. Variables `%公司%` / `%联系人%` / `%国家%` only (`{{ }}` forbidden)
- `mskit-trade-workbench`: **Workbench data sync & quality** — idempotent ingestion (CSV-ready tables, dedup by normalized company key, score<45 → excluded+competitor), state/coordinate enrichment, new-country setup (workbench-side boundaries / region names / ports), report registration, read-only audits, cached outreach-conversation reads (`refresh: true` forces a mail-server pull)
- `mskit-trade-hygiene`: **Outreach data hygiene** — recipient filtering (never mail system mailboxes / internal employees / guessed addresses), MCP `send-email` dryRun pre-send checks, post-send bounce/reply scans via `get-mail-conversations` / `query-emails`, status sync (EmailRecord BOUNCED + contact verification), no direct IMAP/SMTP or `config/`
- `mskit-trade-crm`: **Teyi CRM sync (Qoder Browser Agent)** — drives the user's connected Microsoft Edge to open https://et.topease.net, enter the CRM, filter customers whose status is 已建档, export them, hand the list to the specialist subagents for background checks and workbench ingestion, then writes results back in the CRM: ingested customers → status 已背调, rejected customers → 淘汰 label 无意向 (confirmation-gated, per-company screenshot evidence, honest reconciliation of counts)

## Core Workflow (Workflow A: Develop Customers by Country)

Prerequisite: a valid our-company profile must exist in workbench AppData `user-profile` (MCP-only; no local `profile/` fallback). If MCP is unavailable, the key is missing or it is a template skeleton, the plugin refuses to work; create it with `mskit-trade-profile` only after the user supplies company materials and explicitly asks.

```
Phase 0  (only when materials are supplied and profile creation is requested) Our company profile — generated from prompts / company intro / product catalog / website → MCP `upsert-app-data` key `user-profile` (no `profile/` directory)
   ↓
Step 1  Input country — confirm the target country (plus industry / size conditions)
   ↓
Step 2  Find customers in that country based on our profile — mskit-trade-scout-agent outputs the lead list
   ↓
Step 3  Customer scoring — mskit-trade-report-agent: match score (0–100) + credibility (p1/p2/p3)
   ↓
Step 4  Write development letters — mskit-trade-mail-agent: fixed four-paragraph format
   ↓
Step 5  Inject into workbench — orchestrating agent calls MCP mskit-mcp-server
```

### Customer Scoring Criteria

| Dimension | Meaning |
|------|------|
| Match Score (0–100) | Cooperation probability estimated by comparing our company profile with the customer profile; higher = better fit |
| Credibility p1/p2/p3 | Reliability of the customer's information: p1 high (cross-verified) / p2 medium (partially verified) / p3 low (single source or questionable) |

> The two dimensions are independent: a high match score does not imply high credibility. Prioritize letters for "high match + p1/p2".

### Fixed Format for Development Letters

Strictly four paragraphs: `Opening → Paragraph 1 (what we know about them) → Paragraph 2 (our matching products) → Closing`.

> "Our company profile" (our side, from user materials) and "buyer profile" (the overseas customer, from background checks) are different concepts, produced by `mskit-trade-profile` and `mskit-trade-report` respectively.

### Working-Directory Layout (Country-First)

The project root contains **top-level country-code directories only** — no `countries/`, `reports/` or `customers/` wrapper. Create a directory on first use for each country encountered:

```
<project root>/
  US/
    Altius Manufacturing公司报告.md      # individual company background report
    North Star Fasteners公司报告.md
    companies.json                        # this country's report registry (one per country)
    search-list/                          # country search reports, one dated file per run
      MSKIT_US_Lead_Report_2026-11-30.md
      MSKIT_US_Lead_Report_2026-12-02.md
    emails/                               # drafted outreach letters for this country (optional)
  DE/
    ...
```

`<CC>` = ISO two-letter uppercase country code (`MULTI` if undetermined). User profile, mail templates and SMTP settings are **not files** — they live in workbench AppData via MCP.

### Report Output (Two Types)

Both types are written under their country directory in the **user's current working directory**; directories are created automatically:

| Report Type | Output Path | Naming Rule |
|---------|---------|---------|
| Individual customer background report（公司报告） | `<country>/<company>公司报告.md` | `<country>` = ISO two-letter code (e.g. `US`, `DE`; `MULTI` when undetermined); same customer overwrites/updates |
| Country search report（按国家搜索的报告） | `<country-code>/search-list/MSKIT_<CC>_Lead_Report_<YYYY-MM-DD>.md` | ISO two-letter uppercase (US/DE/FR/GB); date in filename; each run is a new dated file, never overwrite |

### Teyi Spreadsheet Processing (Identify the Type First, Then Route)

Teyi Consulting xlsx files share 36 columns but come in two content types. The **orchestrating agent first reads the sheet to determine the type** (Python openpyxl/pandas via Bash, or the Qoder Excel plugin) before routing; the two executors are chained via `mskit-mcp-server`:

| Sheet Type | Determination Basis | Executor |
|---------|---------|--------|
| **Company List** | Multiple rows = multiple different companies; "Contact" mostly N/A; emails are corporate public mailboxes | `mskit-trade-company-agent` |
| **Contact List** | All rows belong to the same company; rows are different contacts (name + job title) | `mskit-trade-contact-agent` |

**Type A · Company List Executor**:
1. Read **columns A–R** (company information; multiple companies + public emails), deduplicate by domain/company name
2. **Check the workbench first**: `list-customers` (paginate by country) / `query-customers` (by company name); REMOVE companies already in the DB and report their names + `indexCode`. No report, no outreach, no re-ingestion for them; if the query fails, stop the report step rather than assume they are new
3. **Generate a report for every remaining company** via `mskit-trade-report` (entity/operations/trade/reputation/risks); archive under `<country>/` and register in `<country>/companies.json` (one registry per country); ask the user before regenerating an existing report
4. **Notify whether they qualify**: qualified / partially qualified / not qualified + match score (0–100) + risk warnings — notify regardless of outcome, flag unqualified cases prominently
5. **Letters to public emails (confirmation-gated)**: show the four-paragraph letters for review; only after explicit confirmation call `mskit-trade-send` to run `send-email` dryRun then `send-email`; then check and analyze bounces
6. **Insert into the workbench**: company info / domain / country / background check / match score / public email / letter → `mskit-mcp-server`

**Type B · Contact List Executor**:
1. Read **columns S–AJ** (contact information; one company + multiple contacts), classifying contacts into real-name / generic email / no email / questionable
2. **Pull from the workbench**: company record, public email list and already-stored contacts (dedup baseline) from `mskit-mcp-server`. **Backend-missing fallback** (only after the workbench existence check confirmed the company is NOT in the DB): first generate a customer report via `mskit-trade-report` (archived under `<country>/`, registered in `<country>/companies.json`); ingest automatically on High credibility, otherwise list doubts and ingest only after user confirmation; if the MCP pull itself fails, state so truthfully, fall back to minimal use of sheet fields, never fabricate background-check data
3. **Deduplicate and insert contacts**: match by normalized email (or name + role when email is missing), insert only new contacts, report duplicates
4. **Role-tailored letters**: decision-makers get strategic ROI, store managers end-point sell-through, sales staff selling points and quotation support, finance staff costs and terms; one letter per real-name contact (`email-<contact>.md`), one shared letter for generic emails (`email-general.md`), no-email contacts flagged separately; four-paragraph letters written to `<working directory>/<country-code>/emails/<company-id>/`
5. **Send only after user confirmation**: show letters first; when explicitly confirmed, call `mskit-trade-send` to run `send-email` dryRun before sending, avoid duplicate sends to public emails, check and analyze bounces

> Pipeline dependency: Type A must insert companies into the workbench before Type B can pull them. MCP tool names are identified from the actual runtime schema rather than hardcoded; failures must be stated truthfully and never fabricated. Internal employee emails (creator / follow-up person) are not mailed, not inserted and not written into reports.

### Orchestration Rules (Qoder Subagents)

The main agent dispatches each specialist with the Agent tool using its `name` from frontmatter → the specialist returns its deliverable as its **subagent result** → the orchestrating agent relays it verbatim to the next phase and compiles the final answer. Subagents never call one another. Specialized deliverables must be produced by the corresponding specialist; the orchestrator only orchestrates, relays and compiles. See `qoder.md` and `agents/mskit-trade-lead.md`.

## MCP Service

`mskit-mcp-server` is declared in the plugin root `.mcp.json` (`type: http`) and referenced by `mcpServers` in `plugin.json`. It serves five purposes:

1. **Workflow A Step 5**: inject leads / scores / letters / profile summary into the workbench
2. **Teyi Company List Executor**: insert background-checked company data
3. **Teyi Contact List Executor**: pull company records + public emails, insert contacts (chained with the company list executor)
4. **Workbench Data Officer**: idempotent batch ingestion, state/coordinate enrichment, new-country setup (workbench-side boundaries / region names / ports via app-data), report registration, read-only audits
5. **Follow-up Cadence Manager**: pull email history, register sends and bounce statuses, advance devStatus

- The URL is a **placeholder** (`http://localhost/mcp`); configure the real endpoint before use (see `CONNECTORS.md`, then `/mcp reload`)
- Tool names are determined by the schema actually exposed at runtime, not hardcoded
- When MCP is not connected / tools are missing / no records are found, state so truthfully and display the complete results; never fabricate a successful injection or pull

## Email Sending and Bounce Handling (MCP-only)

The `mskit-trade-send` skill performs actual sending through the mskit workbench MCP:

1. **Pre-send check**: call `send-email` with `dryRun: true` to validate recipient, placeholders and duplicates (`wouldSend` / `alreadySent`). No local config is read or created.
2. **Send**: after explicit user confirmation, call `send-email` with `customer` / `to` / `subject` / `body` / `stage`; SMTP settings are taken from AppData `smtp-settings` by the workbench. EmailRecord is written and NEW → CONTACTED advances automatically.
3. **Reply / bounce check**: use `get-mail-conversations` / `query-emails` and `mark-email` for statuses; correlate by recipient + subject because servers may rewrite Message-ID.
4. **Bounce analysis**: classify each bounce (address does not exist / invalid domain / mailbox full / policy rejection / spam / temporary failure) and give a remedy. See `skills/mskit-trade-send/references/bounce-codes.md`.

> No `config/` directory, no local mail file, no direct SMTP/IMAP from the plugin — profile, templates and SMTP settings all live in workbench AppData via MCP.

## Email Template Generation

`mskit-trade-template` generates reusable templates from user prompts and saves them to the **workbench backend** (AppData `email-templates`, via `upsert-app-data`, mode `merge` by template id). Templates use the four-paragraph structure with the three supported variables `%公司%` / `%联系人%` / `%国家%` (the workbench mail editor auto-substitutes them; `{{ }}` is forbidden); they are fetched back via `get-app-data` for `mskit-trade-mail-agent` to apply.

## Directory Structure

```
mskit-trade/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest (identity + component paths)
├── commands/
│   ├── mskit-trade-flush.md # Slash command: shortcut to the Teyi CRM sync skill
│   └── mskit-trade-version.md  # Slash command: print the plugin version
├── hooks/
│   ├── hooks.json           # SessionStart hook declaration
│   ├── scripts/
│   │   └── session-context.js       # Prints references/session-context.md to stdout
│   └── references/
│       └── session-context.md       # Project brief injected at session start
├── .mcp.json                # MCP connector declaration (mskit-mcp-server, type: http)
├── agents/                  # 7 specialist subagents
├── skills/                  # 9 built-in skills (with references/ templates in search, report and send skills)
│   ├── mskit-trade-search/
│   │   └── references/
│   │       └── country-lead-report-template.md        # 地区报告模板 + 17-column CSV
│   ├── mskit-trade-report/
│   │   └── references/
│   │       └── company-background-report-template.md  # 背调报告模板
│   └── mskit-trade-send/
│       └── references/
│           └── bounce-codes.md         # Bounce cause classification and remedies
├── LICENSE
└── README.md
```

> Runtime files in the user's working directory: top-level country-code directories `<CC>/` ONLY — each holds `<company>公司报告.md`, `companies.json` and `search-list/` (dated country search reports), with email drafts in `<CC>/emails/`. Never create `countries/`, `reports/` or `customers/` top-level directories. User profile, mail templates and SMTP settings are **not files** — they live only in workbench AppData via MCP; never create `profile/` or `config/` directories, including in new projects.

## Usage

After installing and enabling this plugin in Qoder, describe your need in natural language (or trigger `/mskit-trade-lead` manually). Examples:

- Based on the company introduction and product catalog I provide, generate our company's profile.
- Help me develop customers in Germany: find customers, score them, write development letters, and inject them into the workbench.
- Find a batch of housewares importers in France and grade them by match score and credibility.
- Write a four-paragraph development letter for the key customers found above.
- This Teyi sheet contains multiple companies + corporate public emails: background-check each one, notify whether they qualify, send development letters, and insert them into the workbench.
- This Teyi sheet contains one company + multiple contacts: after pulling company data from the workbench, write a letter tailored to each contact by job title, and insert the contacts.
- Ingest this country report into the workbench, then audit the data quality.
- Run the next follow-up wave for our US customers, handle bounces and advance statuses.

## Slash Command

- `/mskit-trade-flush` — one-command shortcut for the **Teyi CRM sync** workflow. It loads the `mskit-trade-crm` skill and runs all seven phases: open https://et.topease.net in the connected Edge → confirm login → filter customers with status 已建档 → export → background-check / ingest via `mskit-trade-company-agent` → write back 已背调 / 淘汰+无意向 → reconcile. Requires the Qoder browser connection / Edge extension and a manual login once (see the skill's setup section). CRM write-back is confirmation-gated — review the plan before approving.

`rules/` is supported but none are shipped — orchestration lives in `qoder.md` and the subagent definitions. One **SessionStart** hook ships in `hooks/hooks.json`: it runs `hooks/scripts/session-context.js`, which prints `hooks/references/session-context.md` to stdout so every new / resumed / cleared / compacted session receives a short business brief (our company, the customer development loop and typical tasks). Edit that markdown file to tune the injected context.

## Migration Notes (WorkBuddy Team Expert Package → Qoder Plugin)

| WorkBuddy Team expert package | Qoder plugin |
|---|---|
| `.codebuddy-plugin/plugin.json` | `.qoder-plugin/plugin.json` (also accepts `.claude-plugin/plugin.json` as fallback) |
| `settings.json` binding the lead agent | `settings.agent` inside `plugin.json` (honored by Qoder CLI; otherwise trigger `/mskit-trade-lead`) |
| `expertType` / `teamInfo` / `members` / `quickPrompts` / `displayDescription` / `categoryId` / `avatar` | Not used; replaced by `displayName`, `descriptionZh`, `keywords` and subagent definitions |
| Selected in the WorkBuddy Expert Center | Installed / enabled through Qoder plugins (`/plugins`, `qodercn plugins install`, or local directory) |
| TeamCreate → dispatch → SendMessage relay | Agent tool subagent dispatch → subagent result return → orchestrator relay |
| `workbuddy-sheetagent` Excel skill | Python (`openpyxl` / `pandas`) via Bash or the Qoder Excel plugin |
| `.mcp.json` with `x-workbuddy` display metadata | `.mcp.json` with `type: http` + `description` |
| `avatars/` role portraits | Not used (Qoder supports an optional `logo` field) |
