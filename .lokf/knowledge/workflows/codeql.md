---
type: Service
id: https://w3id.org/lmodel/iso27001/knowledge/workflows/codeql
genre: reference
title: CodeQL (codeql.yml)
description: "The CodeQL workflow, `.github/workflows/codeql.yml`: on a push to main, every pull request, every Wednesday at 03:41 UTC and by hand, it scans the repository's Python, JavaScript and workflows with GitHub's CodeQL and adds each finding to the code scanning alerts."
resource: .github/workflows/codeql.yml
sources:
  - id: codeql.yml
    resource: .github/workflows/codeql.yml
    title: the header comment, the on key and the job
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:37:43Z"
status: draft
---

# CodeQL (codeql.yml)

`.github/workflows/codeql.yml` is the workflow named "CodeQL". It runs on a push to `main`, on every pull request, every Wednesday at 03:41 UTC, and by hand.[^codeql.yml] Its one job, `analyze`, runs once for each of three languages, `actions`, `javascript-typescript` and `python`, under a read-only token beside `security-events: write`. Each run reads that language without building or running it, and adds its findings to the code scanning alerts.

[^codeql.yml]: .github/workflows/codeql.yml, the header comment, the on key and the job
