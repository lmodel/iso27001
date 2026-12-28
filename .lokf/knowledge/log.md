# Change Log

## 2026-12-28

* **Added**: Scorecard (scorecard.yml), from `.github/workflows/scorecard.yml`; a gap the coverage sweep's folder-level source row for `.github/workflows/` had masked.
* **Added**: CodeQL (codeql.yml), from `.github/workflows/codeql.yml`; the same gap as Scorecard's.
* **Changed**: the source map now counts eleven files in `.github/workflows/`; `scorecard.yml` and `codeql.yml` had no concept and no row of their own.
* **Changed**: the `pack` job now also builds an evidence table of each concept's trust events; `knowledge-release.yaml` gained that step since this concept was last checked.
* **Changed**: the trigger paths now also name `SPEC.md`, any `exhibit.json` and `ktl-website/**`, added to `knowledge-website.yaml` since this concept was last checked.
* **Changed**: the schedule is 06:17 UTC, not 06:00, and the `validate` job now also checks run records against `.lokf/schema/run-record.yaml`; both changed in `knowledge-registrar.yaml` since this concept was last checked.
* **Changed**: added the typed relation `about` to the iso27001 LinkML schema dataset; the `lokf-adapt-check` job this concept already describes is checking that dataset's adapt copy.
* **Changed**: added the typed relation `about` to Semantic release and Knowledge Release, the two workflows this playbook's own body already names and links to.
* **Changed**: added the typed relation `dependsOn` to Knowledge website, the workflow this concept's own body already says builds and publishes the site.
* **Changed**: added the typed relation `references` to Update the upstream pins, the playbook this concept's own body already links to for what a finding asks for.
* **Rewrite**: `knowledge-sync.yaml` now runs daily rather than weekly, added a fourth job (`lock`) and holds workflow changes for a person to apply rather than gating them through a review Environment; the old body named none of this.
* **Rewrite**: `knowledge-librarian.yaml` now fires daily, gated to one weekday a repository picks, runs six jobs rather than three, installs the skill with the sidecar's `ktl` command rather than a pinned checkout, and adds a run-record system under `.lokf/runs/`; the old body named none of this.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The knowledge website workflow and the documentation site describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `iso27001.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-31

* **Prose**: reworded 5 concept bodies in plain English, splitting long sentences and blocks. No fact, link, number or frontmatter changed.
* **Changed**: `tests/test_data.py` now checks over the examples the rules no validator checks, so the validate-data playbook and the test-data concept say which.
* **Changed**: the security policy now names the three assets a release carries, as SECURITY.md does.
* **Changed**: the security properties follow the names ISO/IEC 27000 gives them, since ISO's record of the 2026 edition no longer calls it a vocabulary.
* **Prose**: reworded 22 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: iso27001 LinkML schema, from `src/iso27001/schema/iso27001.yaml` and its adapt copy.
* **Added**: ISO Open Data records of ISO/IEC 27001, from `src/iso27001/schema/iso-open-data/`.
* **Added**: SSSOM mappings to released lmodel schemas, from `src/iso27001/mappings/`.
* **Added**: Generated artefacts, from the justfiles and `.linkml/generators.yaml`.
* **Added**: Test data and tests, from `tests/`.
* **Added**: Scope, influences and what is left out, from the README and `docs/about.md`.
* **Added**: How the schema names its elements and links records, from `docs/about.md` and the schema.
* **Added**: Information security management system (ISMS), a glossary term, from the schema.
* **Added**: Annex A control, a glossary term, from the schema.
* **Added**: Statement of Applicability, a glossary term, from the schema.
* **Added**: Documented information, a glossary term, from the schema.
* **Added**: Risk treatment, a glossary term, from the schema.
* **Added**: Nonconformity, a glossary term, from the schema.
* **Added**: Information security event and incident, a glossary term, from the schema.
* **Added**: ISO/IEC 27001:2022, the standard the schema models, from ISO Open Data's records.
* **Added**: ISO Open Data, the source of the pinned records, from its open data page.
* **Added**: Regenerate and test after a schema change, from CONTRIBUTING.md and the justfiles.
* **Added**: Validate ISMS data against the schema, from `docs/index.md`.
* **Added**: Update the upstream pins, from `scripts/check_upstream_release.py`.
* **Added**: Merge the standard's text into a private copy, from `src/iso27001/schema/OVERLAY.md`.
* **Added**: Cut a release, from `.releaserc.json` and CONTRIBUTING.md.
* **Added**: Licence and attribution, from NOTICE and the README.
* **Added**: Security policy, from SECURITY.md.
* **Added**: AI covenant, from AI_COVENANT.md.
* **Added**: Documentation site, from `website/`.
* **Added**: Build and test (main.yaml), from `.github/workflows/main.yaml`.
* **Added**: Lint & docs (lint-and-docs.yaml), from `.github/workflows/lint-and-docs.yaml`.
* **Added**: Upstream watch (upstream-watch.yaml), from `.github/workflows/upstream-watch.yaml`.
* **Added**: Semantic release (semantic-release.yml), from `.github/workflows/semantic-release.yml`.
* **Added**: Knowledge Librarian (knowledge-librarian.yaml), from `.github/workflows/knowledge-librarian.yaml`.
* **Added**: Knowledge Registrar (knowledge-registrar.yaml), from `.github/workflows/knowledge-registrar.yaml`.
* **Added**: Knowledge Release (knowledge-release.yaml), from `.github/workflows/knowledge-release.yaml`.
* **Added**: Knowledge sync (knowledge-sync.yaml), from `.github/workflows/knowledge-sync.yaml`.
* **Added**: Knowledge website (knowledge-website.yaml), from `.github/workflows/knowledge-website.yaml`.
* **Added**: Knowledge sources map, the librarian's scrape map of this repository.
* **Removal**: the sidecar's two example services, which the real concepts replace.
* **Initialization**: Scaffolded the LOKF bundle for iso27001 with placeholder
  services. Real concepts to follow.
