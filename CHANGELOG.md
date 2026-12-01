# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-01

### Fixed
- Built the HubSpot deal search body in a dedicated `Build Deal Search Query` Code node and switched HubSpot HTTP requests to `genericCredentialType` with `httpBearerAuth` (`YOUR_HUBSPOT_CREDENTIAL`) for cleaner cross-version n8n import and execution.

## [1.0.0] - 2026-12-01

### Added
- Initial n8n workflow (`workflow.json`) combining a 30-minute schedule trigger and a header-authenticated webhook trigger (`/webhook/champion-signal-ingest`).
- HubSpot open-deal search, owner lookup, v4 deal-to-contact association ranking, and batch contact property retrieval with `429`/`5xx` retry and backoff logic.
- Cross-referencing engine correlating email bounce indicators and LinkedIn/role/company changes with departure keyword detection, risk scoring (`0–100`), threshold filtering, and cooldown deduplication.
- Safe defaults (`DRY_RUN=true`, all write/alert flags `false`) with guarded CRM note/task/deal-flag writes, Slack alerting, and structured run telemetry.
- Comprehensive engineering documentation (`README.md`), liability disclaimer (`DISCLAIMER.md`), MIT license (`LICENSE`), environment template (`.env.example`), `.gitignore`, and sanitized sample outputs (`examples/sample-output.md`).