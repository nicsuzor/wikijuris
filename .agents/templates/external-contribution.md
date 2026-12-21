---
id: external-contribution
title: Integrate an external contribution batch
type: template
alias: [wf-wikijuris-external-contribution-integration]
description: 'Worker: integrate an external contribution batch into the textbook -- attribution, editorial conformance to the repository''s own guidelines, primary-source fact-check, and a clean commit.'
---

## Authority

`docs/agents/INSTRUCTIONS.md` in `nicsuzor/wikijuris` is the sole authority on editorial doctrine. This template never restates it: where doctrine matters it names the source section and stops. A rule here that states a specific the source lacks (a style version, statute, database, category list) is a defect in this template: fix the template, don't follow it. Check structure, ledgers and file lifecycle are this template's own.

## What this does

Integrates an externally authored contribution batch (Word, spreadsheet, video or multimedia, plain text or markdown; from co-authors, partners such as IP Australia, or student cohorts) into the WikiJuris textbook, ending in commits pushed to a GitHub contribution branch for Nic's editorial sign-off.

## Preconditions

- Clean checkout of `nicsuzor/wikijuris` on `main` in sync with origin.
- Guidelines path resolved from the repo's `CLAUDE.md` pointer; read in full at the working commit before touching content, SHA recorded. Don't edit `CLAUDE.md`.
- `content/ausip/credits.md` and `content/cyberlaw/credits.md` reachable; pandoc, python-docx, openpyxl and the Jekyll build available.

## Ingestion

Raw files to `incoming/{batch_id}/` with a manifest (files, formats, contributors, date received). Convert to `incoming/working/{batch_id}-{item_id}-converted.md`: Word styles to heading levels, images to `assets/images/{batch_id}/` with alt text, notes to the source's footnote convention; spreadsheet rows to working units per target section (confirm column sets against the actual workbook); videos checked accessible, timestamps matched to learning objectives, captioned; infographics with an adjacent text alternative.

## Checks (each halts on failure)

1. **Attribution**: every unit traces to a named contributor whose name reaches `credits.md`. Consent is not in scope (for student batches it was settled upstream by the editor); never halt, ask or record a risk on it. Publishing approval is the editor's alone.
2. **Editorial conformance**, applying every governing source section (Core Principles; Editorial Guidelines; Quality Standards; Formatting Standards; When in Doubt), with a ledger line per check marked PASS / FIXED / ROUTED-TO-HUMAN: content-treatment answer per unit; jurisdiction labels; proportionate comparative passages; every Red Flag checked (advisory: record and route to Nic, never a hard fail); only listed block IAL classes; citations per the source; technical terms; duplication; structure; contentious or unverifiable points raised as GitHub issues rather than assumed.
3. **Fact-check** every claim, one ledger row each (claim, source checked, resolving URL, PASS/FAIL), 100% PASS required; failures corrected, excised at clause level, or raised as an issue, never softened:
   - Statutes against current consolidated legislation; cases by name, neutral and report citation, court, year and pinpoint against the official record; propositions match the holding or text.
   - Verify a source exists (DOI, issue contents, publisher record) before checking what it says; a start page inside another article's span is a fabrication tell.
   - AustLII blocks agents: never evade it; use legislation.gov.au, legislation.nsw.gov.au and official court sites. Record the route.
   - A URL passes only if live **and** pointing where claimed after redirects. `eresources.hcourt.gov.au/showCase/...` returns 200 to a generic index; use `https://www.hcourt.gov.au/sites/default/files/eresources/<year>/HCA/<no>.pdf`.
   - Statistics re-cited to the document that actually contains them.
   - Passages about identified or pseudonymised people before the courts are top severity: posture, offence, dates and ages verbatim against the record.
   - Where the primary is unreachable, record the basis actually used; never certify an unseen pinpoint. Rows carry grep-confirmed `file:line`.
   - After corrections, a fresh agent who made none re-derives the highest-severity items from primary sources; finish with a footnote integrity check (each `[^ref]` defined exactly once, no orphans).

## Integration and close-out

- Curate to `incoming/working/{batch_id}-{item_id}-curated.md`; non-integrated material to `-leftovers.md`, substantive leftovers drafted as issue text.
- Work only on `contrib/{batch_id}-{topic}`, never `main`. Integrate into `content/ausip/` or `content/cyberlaw/`, update `credits.md`, commit per the source's Git Workflow section, and push `contrib/{batch_id}-{topic}` to GitHub (`origin`). Valid just-the-docs front matter; tables and cross-references render.
- Move originals to `incoming/processed/{batch_id}/`; working ledgers and logs go in the PKB report or task record, never the repo or an interactive `scratch` folder; `incoming/working/` left with nothing from this batch.

## Output

The pushed GitHub contribution branch with integrated content and credits, plus a PR description draft in the PKB task report for the editor (plain "check" not "gate"): attribution result, conformance list with the guidelines SHA, red-flag hits, fact-check counts, files changed, clean-up confirmation, leftover issue drafts. The PR, issues and merge are Nic's: this is a public repository and only he merges.
