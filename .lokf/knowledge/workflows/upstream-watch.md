---
type: Service
id: https://w3id.org/lmodel/iso27001/knowledge/workflows/upstream-watch
genre: reference
title: Upstream watch (upstream-watch.yaml)
description: "The Upstream watch workflow, `.github/workflows/upstream-watch.yaml`: every Monday at 07:00 UTC and by hand, its iso-records job runs `scripts/check_upstream_release.py` against ISO Open Data's live dataset and licence, and on a finding opens or updates the issue titled Upstream watch: ISO's records of ISO/IEC 27001 have changed."
resource: .github/workflows/upstream-watch.yaml
sources:
  - id: upstream-watch.yaml
    resource: .github/workflows/upstream-watch.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:37:43Z"
status: draft
references:
  - https://w3id.org/lmodel/iso27001/knowledge/playbooks/update-upstream-pins
---

# Upstream watch (upstream-watch.yaml)

`.github/workflows/upstream-watch.yaml` is the workflow named "Upstream watch". It runs every Monday at 07:00 UTC and by hand, since nothing in a pull request can change what it checks.[^upstream-watch.yaml] Its one job, `iso-records`, reads the checkout and holds `issues: write`. It runs `scripts/check_upstream_release.py` on the runner's Python, which sends no token. On a finding, `.github/scripts/report-issue.sh` opens the issue titled "Upstream watch: ISO's records of ISO/IEC 27001 have changed", or comments on the open one. [Update the upstream pins](../playbooks/update-upstream-pins.md) says what each finding asks for.

[^upstream-watch.yaml]: .github/workflows/upstream-watch.yaml, the header comment, the on key and the jobs
