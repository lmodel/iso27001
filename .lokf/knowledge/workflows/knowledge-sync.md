---
type: Service
id: https://w3id.org/lmodel/iso27001/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: each day at 04:10 UTC and by hand, it moves the sidecar's copies and the skills pin to the newest Knowledge Trust Ladder release through one pull request, opened with the `KNOWLEDGE_SYNC_TOKEN` secret, and holds any workflow change the release brings for a person to apply by hand."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:37:43Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync", a copy of the ktl-sidecar template. It runs by hand, and each day at 04:10 UTC, so a release reaches this host within a day.[^knowledge-sync.yaml] One pull request is open at a time: a later run that finds a newer release replaces its branch's commits with a sync to that release, and a tag whose pull request a person closed without merging is not proposed again by the schedule.

Four jobs, each in the `knowledge-sync` Environment for the index credential alone:

- `earlier` reads the pin in `.lokf/pyproject.toml`, the newest release and this workflow's last pull request, under a token that only reads the repository and its pull requests.
- `sync` reads that release's manifest and templates through `.lokf/scripts/knowledge-sync.sh` and writes the copies that differ, under a read-only token with no git credentials on disk.
- `lock` checks that patch again with the default branch's own copy of the script, and has `uv` resolve the lock again from the index.
- `publish` puts the patch on with the default branch's own copy of the script, which keeps every workflow as it is here, and holds any workflow change the release brings for a person to read, as the `knowledge-sync-workflows` artifact, rather than pushing it. It opens or refreshes one pull request with the `KNOWLEDGE_SYNC_TOKEN` secret. Without the secret, it attaches the patch to the run instead and opens nothing.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
