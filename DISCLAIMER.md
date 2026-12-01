# Disclaimer & Liability Limitation

## Educational & Architectural Demonstration Purpose

Use at your own risk. The code, workflows, configuration templates, and documentation provided in the `n8n-hubspot-champion-departure-open-deal-risk-alert` repository are provided for educational and architectural demonstration purposes only. They are not guaranteed to fit every organizational process, schema, or compliance requirement without thorough review and testing.

## No Liability

The author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including, without limitation, loss of revenue, pipeline, deals, data, goodwill, or business interruption—resulting from the use, misuse, modification, or deployment of these workflows, scripts, or templates, even if advised of the possibility of such damages.

## CRM Data, Lead Routing & Alerting Risks

CRM and sales-operations automation carries inherent operational risks:

* **False Positives & Misleading Alerts:** Email bounces can occur due to temporary mail-server issues, spam filters, or security gateways rather than employee departures; job titles on external profiles can be delayed, ambiguous, or misclassified.
* **Misconfigured Filters & Property Mappings:** Incorrect deal stage exclusions, amount thresholds, contact association lookups, or custom HubSpot property mappings can flag the wrong deals or omit at-risk accounts.
* **CRM Mutations & Ownership/Routing Impact:** Enabling write actions (`WRITE_CRM_NOTE`, `WRITE_CRM_TASK`, `WRITE_DEAL_RISK_FLAG`) or downstream automations can create unwanted records, overwrite deal fields, or alter rep follow-up workflows if not validated in staging.
* **Rate Limits & Alert Fatigue:** Aggressive polling intervals, high `MAX_DEALS_PER_RUN` values, or overly permissive risk thresholds can exhaust API rate limits or flood Slack channels and inboxes.

Always verify write and mutation behavior and test safely with synthetic records (`zzz_TEST_` / `example.invalid`) in a non-production environment before running against live CRM records or live notification channels.

## User Responsibility & Legal Compliance

You are solely responsible for:

1. **Regulatory & Contractual Compliance:** Complying with all applicable laws, regulations, and third-party agreements, including data-protection and privacy laws (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to sales-rep activity or performance visibility, and API terms of service for HubSpot, Slack, n8n, and any connected data or enrichment providers.
2. **Credential & Webhook Security:** Protecting API tokens, webhook authentication secrets, and n8n instance access, and sanitizing logs and exports before sharing.
3. **Staged Testing & Validation:** Conducting proper testing in a safe/staging environment with `DRY_RUN=true` before connecting any workflow to production environments, live customer data, or live team channels.

---

**dhRobin Systems**  
Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)