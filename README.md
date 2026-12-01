# n8n HubSpot Champion Departure Open-Deal Risk Alert

Cross-references open HubSpot deal contacts against email bounce signals and LinkedIn/role updates so AEs and sales managers get alerted early when a deal champion leaves—safely gated by dry-run defaults, risk scoring thresholds, and idempotency cooldowns.

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Waiting until a deal stalls or slips to notice a champion left costs pipeline. Firing an alert on every bounce or minor title tweak creates noise and duplicate CRM updates.

| Design Dimension | Operational Problem | Solution in This Workflow |
| :--- | :--- | :--- |
| **Reliability** | Transient CRM API timeouts, `429` rate limits, expression quirks in JSON bodies, or malformed webhook payloads can drop risk checks or crash runs. | Builds the deal search query in a dedicated Code node, uses `neverError: true` on search, checks HTTP status codes explicitly, and retries with backoff + jitter on enrichment and mutation calls. |
| **Idempotency** | Repeated 30-minute polls or webhook retries spam Slack or create duplicate tasks. | Stores cooldown timestamps per `(dealId, contactId, signalFingerprint)` in workflow static data and enforces `ALERT_COOLDOWN_HOURS` (default `72h`) with automatic stale-key pruning. |
| **Safety Gates** | Unvetted workflows can overwrite deal fields, create noisy notes/tasks, or post premature alerts to live channels. | Defaults to `DRY_RUN=true` and all write/alert flags `false`, with explicit synthetic test record detection (`zzz_TEST_` and `example.invalid`). |
| **Observability** | Silent no-ops or partial API failures make it hard to tell whether zero alerts meant healthy pipeline or broken auth. | Emits structured telemetry (`skippedSummary`, `fetchWarnings`, `errorStage`, `httpStatus`) on non-alert and error paths, plus detailed action logs when alerts fire. |
| **Schema & Data Integrity** | Contacts may lack emails, deals may lack associations, or custom risk properties may not exist in every HubSpot portal. | Normalizes casing/whitespace, safely handles missing associations or owners, isolates optional custom property writes behind `WRITE_DEAL_RISK_FLAG`, and validates stage/amount filters. |
| **Failure Modes** | A single bad deal association or rate limit spike on one record should not abort evaluation of remaining open deals. | Wraps per-deal lookup errors into `fetchWarnings` while continuing processing across valid deals, and routes search failures cleanly to telemetry. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

The workflow supports both **scheduled polling** (every 30 minutes by default) and **real-time webhook ingestion** (for external email bounce streams or LinkedIn/enrichment title-update events). Both triggers converge into a single normalized pipeline.

### ASCII Architecture Flow

```text
[Schedule Trigger (30m Poll)] ----+
                                  +--> [Normalize Config & Trigger]
[Webhook Trigger (Signal Ingest)] +         |
                                            v
                                  [Build Deal Search Query]
                                            |
                                            v
                                  [HubSpot Search Open Deals]
                                            |
                                            v
                                  [Validate & Filter Open Deals]
                                            |
                                            v
                                  [If Deals Search Succeeded]
                                    /                   \
                                 [True]               [False]
                                   v                     v
                       [Fetch Deal Contacts      [Build Run Telemetry
                        & Owners]                  Summary]
                                   |
                                   v
                       [Cross-Reference &
                        Score Risk]
                                   |
                                   v
                       [If Risk Alerts Found]
                         /               \
                      [True]           [False]
                        v                 v
             [Execute Guarded       [Build Run Telemetry
              Alerts & CRM           Summary]
              Writes]
```

### Mermaid Architecture Diagram

```mermaid
flowchart TD
    sched["Schedule Trigger (30m Poll)"] --> norm["Normalize Config & Trigger"]
    wh["Webhook Trigger (Signal Ingest)"] --> norm
    norm --> query["Build Deal Search Query"]
    query --> search["HubSpot Search Open Deals"]
    search --> validate["Validate & Filter Open Deals"]
    validate --> ifSearch{"If Deals Search Succeeded"}
    ifSearch -- "True" --> enrich["Fetch Deal Contacts & Owners"]
    ifSearch -- "False" --> telemetry["Build Run Telemetry Summary"]
    enrich --> score["Cross-Reference & Score Risk"]
    score --> ifAlert{"If Risk Alerts Found"}
    ifAlert -- "True" --> actions["Execute Guarded Alerts & CRM Writes"]
    ifAlert -- "False" --> telemetry
```

### Stage-by-Stage Node Breakdown

1. **Triggers (`Schedule Trigger (30m Poll)` & `Webhook Trigger (Signal Ingest)`)**
   - `Schedule Trigger (30m Poll)`: Runs every 30 minutes to scan open pipeline deals for bounce flags, title drift, and buffered webhook signals.
   - `Webhook Trigger (Signal Ingest)`: Accepts `POST` payloads at `/webhook/champion-signal-ingest` authenticated with `YOUR_WEBHOOK_AUTH_CREDENTIAL` (`httpHeaderAuth`).
2. **Config & Signal Normalization (`Normalize Config & Trigger`)**
   - Reads `$env` flags (`DRY_RUN=true` and write/alert flags `false` by default), parses CSV settings (`EXCLUDED_DEAL_STAGES`, `ALLOWED_TEST_DOMAINS`), clamps `MAX_DEALS_PER_RUN` (`1..500`), and normalizes incoming webhook payloads.
3. **Query Construction & Deal Search (`Build Deal Search Query`, `HubSpot Search Open Deals`, `Validate & Filter Open Deals`, `If Deals Search Succeeded`)**
   - `Build Deal Search Query`: Builds the HubSpot deal search body excluding `EXCLUDED_DEAL_STAGES`, requesting deal properties (`dealname`, `amount`, `dealstage`, `closedate`, `hubspot_owner_id`, `champion_risk_status`, `champion_risk_score`, `hs_lastmodifieddate`), sorting by `amount` descending.
   - `HubSpot Search Open Deals`: Calls `POST /crm/v3/objects/deals/search` using `YOUR_HUBSPOT_CREDENTIAL` (`httpBearerAuth`) with `neverError: true`.
   - `Validate & Filter Open Deals` & `If Deals Search Succeeded`: Checks HTTP status/error payloads and filters deals by `MIN_DEAL_AMOUNT`.
4. **Contact & Owner Enrichment (`Fetch Deal Contacts & Owners`)**
   - Looks up active owners (`GET /crm/v3/owners?limit=100&archived=false`), fetches v4 deal-to-contact associations (`GET /crm/v4/objects/deals/{dealId}/associations/contacts`), prioritizes primary/champion/decision-maker labels, and batch-reads contact properties (`POST /crm/v3/objects/contacts/batch/read`).
5. **Cross-Referencing, Scoring & Deduplication (`Cross-Reference & Score Risk`, `If Risk Alerts Found`)**
   - Correlates HubSpot bounce fields (`hs_email_bounce`, `hs_email_hard_bounce_reason`), inbound bounce/LinkedIn webhook events, and title/company diffs against prior workflow static data snapshots.
   - Calculates a `0–100` risk score (`HIGH` at `60–79`, `CRITICAL` at `80–100`), applies `RISK_SCORE_THRESHOLD`, and suppresses repeats within `ALERT_COOLDOWN_HOURS`.
6. **Retries, Guarded Mutations & Telemetry (`Execute Guarded Alerts & CRM Writes`, `Build Run Telemetry Summary`)**
   - Retries `429` (honoring `Retry-After` when present) and `5xx` responses with exponential backoff plus jitter up to 4 retries.
   - Previews alerts in dry-run mode; when `DRY_RUN=false` and flags are enabled, optionally patches deal custom properties (`champion_risk_status`, `champion_risk_score`), creates associated Notes (`214` to deal, `202` to contact) or Tasks (`216` to deal), and posts formatted alerts to `SLACK_CHANNEL_NAME` via `YOUR_SLACK_CREDENTIAL`.
   - Emits structured telemetry summaries on non-alert and error paths.

---

## Prerequisites & Required Scopes / Credentials

### n8n Version & Runtime Requirements

- **n8n Version:** `n8n` `1.40+` recommended (`scheduleTrigger` `1.2`, `webhook` `2`, `httpRequest` `4.2`, `code` `2`, `if` `2`).
- **Persistence:** Keep workflow executions and workflow static data enabled so cooldowns and title/company snapshots persist across runs.

### Required Credentials & Scopes

| Credential / Auth | n8n Type | Required Scopes / Permissions | Purpose |
| :--- | :--- | :--- | :--- |
| **HubSpot Bearer Token** (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`) | `httpBearerAuth` | `crm.objects.deals.read`, `crm.objects.contacts.read`, `crm.schemas.contacts.read`, `crm.schemas.deals.read`, `crm.objects.owners.read`; plus `crm.objects.deals.write`, `crm.objects.notes.write`, and `crm.objects.tasks.write` when live CRM writes are enabled | Search open deals, fetch owners/associations/contacts, and optionally write deal flags, notes, or tasks |
| **Slack Bot Token** (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID`) | `slackApi` | `chat:write` (and `chat:write.public` or invite bot to private channel) | Post champion departure alerts to `SLACK_CHANNEL_NAME` when `DRY_RUN=false` and `SEND_SLACK_ALERT=true` |
| **Webhook Header Auth** (`YOUR_WEBHOOK_AUTH_CREDENTIAL` / `YOUR_WEBHOOK_AUTH_CREDENTIAL_ID`) | `httpHeaderAuth` | Shared header name and secret token configured on sender and n8n credential | Authenticate inbound `POST` calls to `/webhook/champion-signal-ingest` |

### Pre-Run Checklist

- [ ] Import `workflow.json` into a sandbox or non-production n8n instance first.
- [ ] Bind `YOUR_HUBSPOT_CREDENTIAL`, `YOUR_SLACK_CREDENTIAL`, and `YOUR_WEBHOOK_AUTH_CREDENTIAL` to real credentials.
- [ ] Keep `DRY_RUN=true` and all `WRITE_*` / `SEND_*` flags `false` for initial testing.
- [ ] Verify whether `champion_risk_status` and `champion_risk_score` exist on HubSpot Deals before enabling `WRITE_DEAL_RISK_FLAG=true`.
- [ ] Use synthetic test records (`zzz_TEST_` prefix and `example.invalid` domain) during dry-run and pilot tests.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Import & Run Safe Dry-Run

1. Import `workflow.json` into n8n and configure environment variables from `.env.example` with `DRY_RUN=true` and all write/alert flags `false`.
2. Run a **Manual Execution** while keeping the workflow inactive to verify deal search, contact enrichment, and telemetry output.

### Step 2: Simulate a Signal Payload in Dry-Run Mode

```bash
curl -X POST "https://your-n8n-instance.example/webhook/champion-signal-ingest" \
  -H "Content-Type: application/json" \
  -H "X-Signal-Ingest-Key: YOUR_WEBHOOK_SIGNAL_SECRET" \
  -d '{
    "signalId": "sig_test_001",
    "source": "linkedin_enrichment",
    "eventType": "linkedin_title_change",
    "email": "zzz_TEST_alex.rivera@example.invalid",
    "contactId": "9001001",
    "previousTitle": "VP of Engineering",
    "currentTitle": "Former VP of Engineering - Advisor",
    "previousCompany": "zzz_TEST_Acme Corp",
    "currentCompany": "Independent Advisory",
    "occurredAt": "2026-12-01T09:00:00.000Z"
  }'
```

Verify that `dryRun: true` and `preview` appear in the output with zero HubSpot mutations and zero Slack messages.

### Step 3: Controlled Pilot on Synthetic or Filtered Deals

1. Restrict scope using `MIN_DEAL_AMOUNT` or `zzz_TEST_` synthetic deals.
2. Set `DRY_RUN=false` and enable a single output first (for example `SEND_SLACK_ALERT=true` to a test channel like `zzz_TEST_champion_alerts`).
3. Run twice in a row to confirm the first run alerts and the second run is suppressed by `ALERT_COOLDOWN_HOURS`.

### Step 4: Production Activation

1. Set `DRY_RUN=false` and enable desired CRM/Slack options (`WRITE_CRM_NOTE`, `WRITE_CRM_TASK`, `WRITE_DEAL_RISK_FLAG`, `SEND_SLACK_ALERT`).
2. Activate the workflow in n8n and monitor `skippedSummary` and `fetchWarnings`.

---

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `DRY_RUN` | boolean | `true` | Master safety gate. Skips all HubSpot mutations and Slack calls and returns alert previews when `true`. |
| `WRITE_CRM_NOTE` | boolean | `false` | Creates a HubSpot Note associated with the deal (`214`) and contact (`202`) when `true` and `DRY_RUN=false`. |
| `WRITE_CRM_TASK` | boolean | `false` | Creates a `HIGH` priority follow-up Task due in 24 hours on the deal (`216`) when `true` and `DRY_RUN=false`. |
| `WRITE_DEAL_RISK_FLAG` | boolean | `false` | Patches `champion_risk_status` and `champion_risk_score` on the deal when `true` and `DRY_RUN=false`. |
| `SEND_SLACK_ALERT` | boolean | `false` | Posts formatted alert blocks to `SLACK_CHANNEL_NAME` when `true` and `DRY_RUN=false`. |
| `SEND_EMAIL_ALERT` | boolean | `false` | Reserved operational flag normalized in config; no external email send executes by default. |
| `TEST_RECORD_PREFIX` | string | `zzz_TEST_` | Case-insensitive prefix identifying synthetic test deals or contacts. |
| `ALLOWED_TEST_DOMAINS` | string (CSV) | `example.invalid,test.example` | Comma-separated domains recognized as non-production test domains. |
| `EXCLUDED_DEAL_STAGES` | string (CSV) | `closedwon,closedlost` | HubSpot `dealstage` values excluded from open-deal queries and filtering. |
| `MIN_DEAL_AMOUNT` | integer | `0` | Minimum numeric deal `amount` required for evaluation. |
| `BOUNCE_LOOKBACK_HOURS` | integer | `48` | Lookback window parameter (hours) normalized into runtime config. |
| `MAX_DEALS_PER_RUN` | integer | `100` | Maximum open deals requested per search run, clamped to `1..500`. |
| `ALERT_COOLDOWN_HOURS` | integer | `72` | Minimum hours before an identical `(dealId, contactId, signalFingerprint)` alert repeats (min `1`). |
| `RISK_SCORE_THRESHOLD` | integer | `60` | Minimum `0–100` score required to emit an alert (`HIGH` is `60–79`, `CRITICAL` is `80–100`). |
| `SLACK_CHANNEL_NAME` | string | `YOUR_SLACK_CHANNEL_NAME` | Target Slack channel name or ID for alert messages. |
| `ALERT_FALLBACK_EMAIL` | string | `sales-ops@example.invalid` | Fallback email when a deal is unassigned or owner email is absent. |
| `HUBSPOT_API_BASE` | string | `https://api.hubapi.com` | HubSpot API base URL (trailing slashes stripped). |

---

## Data / Payload / Field / Assertion Reference

### Inbound Webhook Payload Schema

```json
{
  "signalId": "sig_987654",
  "source": "email_gateway_or_linkedin",
  "eventType": "email_bounce",
  "email": "champion@example.invalid",
  "contactId": "100245",
  "linkedinUrl": "https://www.linkedin.com/in/example-champion",
  "previousTitle": "Director of RevOps",
  "currentTitle": "Former Director of RevOps",
  "previousCompany": "Target Account Inc",
  "currentCompany": "Advisory Group",
  "bounceReason": "550 5.1.1 User unknown",
  "occurredAt": "2026-12-01T09:15:00.000Z"
}
```

- **Bounce `eventType` values:** `email_bounce`, `hard_bounce`, `bounce`, `undeliverable`, `mailbox_full_permanent`
- **LinkedIn / role `eventType` values:** `linkedin_title_change`, `linkedin_update`, `title_change`, `role_change`, `company_change`

### Risk Scoring Rules

| Condition / Signal | Points Added | Notes |
| :--- | :---: | :--- |
| Email bounce (`hs_email_bounce` or bounce signal) | `+45` | Total score capped at `100` |
| LinkedIn/webhook role event or title/company diff vs. snapshot | `+35` | Compares against stored snapshot and incoming event |
| Departure keyword in title (`former`, `ex-`, `formerly`, `alumni`, `retired`, `seeking opportunities`, `open to work`, `consultant`, `advisor`, `independent`) | `+20` | Case-insensitive substring match |
| Multi-channel corroboration (both bounce and LinkedIn/role signal) | `+15` | Boosts high-confidence departures |
| Primary / Champion / Decision Maker association label | `+10` | Prioritizes primary deal stakeholders |
| Senior/executive title keyword (`vp`, `vice president`, `chief`, `cfo`, `cio`, `cto`, `coo`, `cmo`, `cro`, `director`, `head of`, `founder`, `svp`, `evp`) | `+10` | Highlights leadership contacts |

---

## Error Handling, Rate Limits & Edge Cases

- **Search HTTP Errors (`401`, `403`, `429`, `5xx`):** Captured with `neverError: true` on `HubSpot Search Open Deals`, flagged as `pipelineStatus: "error"` with `errorStage`, `httpStatus`, and `errorMessage`, and sent to `Build Run Telemetry Summary`.
- **Rate Limits & Transient Errors:** Enrichment and mutation helpers retry up to 4 times on `429` (using `Retry-After` when available) and `5xx` using exponential backoff (`500ms * 2^attempt` + jitter, capped at `10s` or `15s`).
- **Partial Enrichment Failures:** Per-deal association or batch-read failures are recorded in `fetchWarnings` while other deals continue processing.
- **Empty / Malformed Inputs:** Deals without contacts, contacts without emails, or unassigned owners (`Unassigned AE` -> `ALERT_FALLBACK_EMAIL`) do not crash the run.
- **Concurrency & Rollback:** `dedupKey` cooldowns (`ALERT_COOLDOWN_HOURS`) prevent duplicate alerts across runs and prune keys older than `3x` cooldown. Because `DRY_RUN=true` blocks external writes, dry-run tests require no cleanup; for live test writes, remove or revert records matching `zzz_TEST_` in HubSpot.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `pipelineStatus: "error"` with `401` or `403` | Invalid/expired token or missing HubSpot scopes | Update `YOUR_HUBSPOT_CREDENTIAL` with required `crm.objects.*` and `crm.schemas.*.read` scopes. |
| `deal_patch_failed:400` or `404` | Custom properties `champion_risk_status` or `champion_risk_score` missing on Deals | Create those custom properties on HubSpot Deals or set `WRITE_DEAL_RISK_FLAG=false`. |
| Signals present but `alerts` is empty | Score below `RISK_SCORE_THRESHOLD` or suppressed by `ALERT_COOLDOWN_HOURS` | Check `RISK_SCORE_THRESHOLD` (default `60`), verify `contactId`/`email` match, or inspect `skippedSummary`. |
| Slack dispatch fails in live mode | Bot missing `chat:write`, not in private channel, or bad `SLACK_CHANNEL_NAME` | Grant `chat:write`, invite the bot to the channel, and verify `SLACK_CHANNEL_NAME`. |
| Webhook rejected (`401`/`403`) | Header name or secret does not match `YOUR_WEBHOOK_AUTH_CREDENTIAL` | Align the sender header and n8n `httpHeaderAuth` credential. |

---

## Repository Layout

```text
n8n-hubspot-champion-departure-open-deal-risk-alert/
├── workflow.json               # Importable n8n workflow with sticky notes, retries, and safety gates
├── README.md                   # Complete engineering documentation and runbook
├── DISCLAIMER.md               # Standalone liability limitation and automation risk notice
├── LICENSE                     # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md                # Release history in Keep a Changelog format
├── .env.example                # Environment template with safe placeholders and defaults
├── .gitignore                  # Git ignore rules for secrets, credentials, artifacts, and OS files
└── examples/
    └── sample-output.md        # Sanitized dry-run and telemetry output examples
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-champion-departure-open-deal-risk-alert`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
