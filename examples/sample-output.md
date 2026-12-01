# Sanitized Sample Outputs

Below are sanitized execution outputs produced by `n8n-hubspot-champion-departure-open-deal-risk-alert` using synthetic placeholder data (`zzz_TEST_` and `example.invalid`).

---

## 1. Dry-Run Alert Execution (`DRY_RUN=true`)

When a primary deal contact has both a hard email bounce and a LinkedIn/title transition to `"Former VP of Engineering"`, the workflow calculates a `CRITICAL` risk score (`100/100`) and emits a preview without mutating HubSpot or posting to Slack:

```json
{
  "pipelineStatus": "ok",
  "alerts": [
    {
      "alertId": "risk_9001_40012_1733044800",
      "dedupKey": "9001:40012:b1:l1:former vp of engineering",
      "detectedAt": "2026-12-01T09:20:00.000Z",
      "dryRun": true,
      "isSyntheticTestRecord": true,
      "riskScore": 100,
      "riskLevel": "CRITICAL",
      "deal": {
        "dealId": "9001",
        "dealName": "zzz_TEST_Platform Expansion",
        "amount": 85000,
        "dealStage": "contractsent",
        "closeDate": "2026-12-20",
        "existingRiskStatus": null,
        "existingRiskScore": null
      },
      "contact": {
        "contactId": "40012",
        "fullName": "zzz_TEST_Samira Patel",
        "email": "zzz_TEST_samira.patel@example.invalid",
        "domain": "example.invalid",
        "isPrimaryAssociation": true,
        "associationLabels": [
          "Primary"
        ],
        "jobTitle": "Former VP of Engineering",
        "company": "zzz_TEST_Northstar Cloud",
        "hsEmailBounce": "true",
        "hsHardBounceReason": "550 5.4.1 Recipient address rejected",
        "linkedinUrl": "[https://www.linkedin.com/in/zzz-test-samira-patel](https://www.linkedin.com/in/zzz-test-samira-patel)"
      },
      "owner": {
        "ownerId": "108",
        "name": "Devon Brooks",
        "email": "devon.brooks@example.invalid"
      },
      "reasons": [
        "Email bounce signal (550 5.4.1 Recipient address rejected)",
        "LinkedIn/title update: \"VP of Engineering\" -> \"Former VP of Engineering\"",
        "Title contains departure/transition indicator (\"Former VP of Engineering\")",
        "Corroborated multi-channel departure signal (bounce + profile/role change)",
        "Contact is tagged as Primary / Champion / Decision Maker on open deal",
        "Senior/executive stakeholder role"
      ],
      "recommendedActions": [
        "Contact Devon Brooks to confirm multi-threading coverage on \"zzz_TEST_Platform Expansion\".",
        "Verify zzz_TEST_Samira Patel's current role before next executive or commercial call.",
        "Identify secondary economic buyer or technical sponsor if champion departed."
      ]
    }
  ],
  "skippedSummary": {
    "totalPairsEvaluated": 4,
    "belowThreshold": 2,
    "cooldownSuppressed": 1,
    "syntheticDryRunFiltered": 0
  },
  "fetchWarnings": []
}