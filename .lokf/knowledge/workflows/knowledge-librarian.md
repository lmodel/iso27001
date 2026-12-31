---
type: Service
id: https://w3id.org/lmodel/iso27001/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: daily at 05:17 UTC on this repository's own weekday, and by hand, once `KNOWLEDGE_LIBRARIAN_ENABLED` is true, it runs an agent with the ktl-librarian skill in a read-only job, applies its patch on a clean checkout, opens a review pull request from a job that runs no agent, and writes a run record of how the run ended to the `knowledge-run-records` branch."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:37:43Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian", a copy of the ktl-sidecar template. It fires daily at 05:17 UTC, one cron line for each weekday, and by hand; every job needs the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` to be `true`.[^knowledge-librarian.yaml] A scheduled run goes ahead only on this repository's own day, the one `KNOWLEDGE_LIBRARIAN_DAY` names or else the one its numeric repository ID picks, so repositories that share one agent account spread their runs across the week; a run started by hand goes ahead on any day.

Six jobs, for least privilege:

- `earlier` reads, under a token that can only read pull requests, what became of this workflow's earlier pull requests: one still open stops a scheduled run from opening a second, and one closed without merging is not proposed again until its source moves or a reader asks again.
- `refresh` runs the agent under a read-only token with no git credentials on disk. It installs the ktl-librarian skill with the sidecar's own `ktl` command, decides whether anything waits for the agent, and, where it does, runs it through `.lokf/scripts/knowledge-librarian.sh` and uploads the patch file the agent wrote.
- `apply`, on a runner the agent never shared, applies that patch file with the default branch's own pen and toolkit, validates the result, and hands `publish` the bundle change as a patch artifact.
- `publish` alone can write: it keeps the patch inside the bundle, refuses a change to a person's record, commits, pushes the branch and opens the review pull request.
- `record`, read-only and with no agent, writes a run record of which skill, model and harness ran, on which commit, which checks ran and how the run ended, checked against `.lokf/schema/run-record.yaml`.
- `keep` commits that record to the branch `knowledge-run-records`, under `.lokf/runs/`, without a pull request, so a clone of the default branch holds only the records an earlier pull request merged.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
