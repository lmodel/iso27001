---
type: Service
id: https://w3id.org/lmodel/iso27001/knowledge/workflows/scorecard
genre: reference
title: Scorecard (scorecard.yml)
description: "The Scorecard workflow, `.github/workflows/scorecard.yml`: on a push to main, every Tuesday at 05:17 UTC and by hand, its one job runs the OpenSSF Scorecard, publishes the result the README's badge shows, and uploads each finding as a code scanning alert."
resource: .github/workflows/scorecard.yml
sources:
  - id: scorecard.yml
    resource: .github/workflows/scorecard.yml
    title: the header comment, the on key and the job
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:37:43Z"
status: draft
---

# Scorecard (scorecard.yml)

`.github/workflows/scorecard.yml` is the workflow named "Scorecard". It runs on a push to `main`, every Tuesday at 05:17 UTC, and by hand, though a manual run refuses any branch but the default one.[^scorecard.yml] Its one job, `analysis`, holds `security-events: write` and `id-token: write`. It runs the OpenSSF Scorecard action, publishes the result to Scorecard's API, which the README's badge shows, and uploads the SARIF report so each finding becomes a code scanning alert.

[^scorecard.yml]: .github/workflows/scorecard.yml, the header comment, the on key and the job
