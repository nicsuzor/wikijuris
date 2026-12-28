---
title: wf-wikijuris-external-contribution-integration
alias: [external-contribution]
type: template
description: "Worker: integrate an external contribution batch into the WikiJuris textbook -- attribution, editorial conformance to docs/agents/INSTRUCTIONS.md, primary-source fact-check, and a clean contribution branch for editorial sign-off."
tags: [textbook, wikijuris, workflow, content-pipeline]
---

## Authority

`docs/agents/INSTRUCTIONS.md` in `nicsuzor/wikijuris` is the sole authority on editorial doctrine. This template never restates it: where doctrine matters, it names the source section and stops. Any rule here that introduces a specific detail absent from the source (a style version, statute, database, or category list) is a defect in this template: fix the template rather than following it. Check structure, ledgers, and file lifecycle are this template's own.

## What this does

Integrates an externally authored contribution batch (Word, spreadsheet, video or multimedia, plain text, or Markdown; from co-authors, partner organisations, or student cohorts) into the WikiJuris textbook, ending in commits pushed to a GitHub contribution branch for editorial sign-off.

## Preconditions

- Clean checkout of `nicsuzor/wikijuris` branching from `main` in sync with `origin` (`main` equals the live deployed site at `wikijuris.net`).
- Guidelines path resolved from `AGENTS.md` (`docs/agents/INSTRUCTIONS.md`); read in full at the working commit before touching content, with the commit SHA recorded. Do not edit `AGENTS.md`.
- `content/ausip/credits.md` and `content/cyberlaw/credits.md` reachable; `pandoc`, `python-docx`, `openpyxl`, and the Jekyll build available.

## Ingestion

Save raw files to `incoming/{batch_id}/` with a manifest (files, formats, contributors, date received). Convert to `incoming/working/{batch_id}-{item_id}-converted.md`: map Word styles to heading levels, extract images to `assets/images/{batch_id}/` with alt text, and convert notes to the source's footnote convention. Convert spreadsheet rows to working units per target section (confirm column sets against the actual workbook). Verify videos are accessible, timestamps match learning objectives, and captions exist; pair infographics with an adjacent text alternative.

## Checks (each halts on failure)

1. **Attribution**: Every unit traces to a named contributor whose name reaches `credits.md`. Consent is settled upstream for cohort/partner batches; never halt, ask, or record a risk on consent. Publishing approval rests solely with the repository editor.
2. **Editorial conformance**, applying every governing section of `docs/agents/INSTRUCTIONS.md` (Core Principles; Editorial Guidelines; Quality Standards; Formatting Standards; When in Doubt), with a ledger line per check marked `PASS` / `FIXED` / `ROUTED-TO-HUMAN`: content-treatment answer per unit; jurisdiction labels; proportionate comparative passages; every Red Flag checked (advisory: record and route to the editor, never a hard fail); only listed block IAL classes; citations per the source; technical terms; duplication; structure; contentious or unverifiable points drafted as GitHub issue text rather than assumed.
3. **Fact-check** every claim, one ledger row each (claim, source checked, resolving URL, `PASS`/`FAIL`), 100% `PASS` required; failures corrected, excised at clause level, or raised as an issue, never softened:
   - Check statutes against current consolidated legislation, and cases by name, neutral and report citation, court, year, and pinpoint against the official record; propositions must match the holding or text.
   - Verify a source exists (DOI, issue contents, publisher record) before checking what it says; a start page inside another article's span is a fabrication indicator.
   - AustLII blocks automated agents: never evade it; use `legislation.gov.au`, state legislation portals, and official court sites, and record the route used.
   - A URL passes only if live **and** pointing where claimed after redirects. `eresources.hcourt.gov.au/showCase/...` returns HTTP 200 to a generic index; use `https://www.hcourt.gov.au/sites/default/files/eresources/<year>/HCA/<no>.pdf`.
   - Re-cite statistics to the primary document that actually contains them.
   - Passages about identified or pseudonymised people before the courts are top severity: verify posture, offence, dates, and ages verbatim against the record.
   - Where the primary source is unreachable, record the basis actually used; never certify an unseen pinpoint. Rows carry grep-confirmed `file:line`.
   - After corrections, a fresh checker who made none re-derives the highest-severity items from primary sources; finish with a footnote integrity check (each `[^ref]` defined exactly once, no orphans).

## Integration and close-out

- Curate to `incoming/working/{batch_id}-{item_id}-curated.md`; move non-integrated material to `-leftovers.md`, and draft substantive leftovers as GitHub issue text.
- Work only on `contrib/{batch_id}-{topic}` (or an approved staging branch), never directly on `main`. Because `main` equals the live deployed textbook (`wikijuris.net`), complete all integration, verification, Jekyll build checks, privacy scrubbing, and any `beta.wikijuris.net` preview (`wrangler deploy -e dev`) on the branch *before* any merge to `main`. Integrate into `content/ausip/` or `content/cyberlaw/`, update `credits.md`, commit per the Git Workflow section of `docs/agents/INSTRUCTIONS.md`, and push `contrib/{batch_id}-{topic}` to `origin`. Ensure valid `just-the-docs` front matter and confirm tables and cross-references render.
- Move originals to `incoming/processed/{batch_id}/`. Keep working verification ledgers and logs outside the repository or in the PR comment summary rather than leaving them untracked in the repository or an interactive scratch folder; leave `incoming/working/` empty for this batch.

## Output

The pushed GitHub contribution branch (`contrib/{batch_id}-{topic}`) with integrated content and credits, plus a PR description draft for the repository editor (using plain "check" rather than "gate"): attribution result, conformance list with the guidelines SHA, red-flag hits, fact-check counts, files changed, clean-up confirmation, leftover issue drafts, and readiness notes for beta preview (`wrangler deploy -e dev`). Opening PRs/issues and approving merge into `main`—which triggers immediate live deployment (`wrangler deploy -e wiki`)—belong solely to the repository editor.
