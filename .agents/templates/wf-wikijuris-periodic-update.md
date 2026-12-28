---
title: wf-wikijuris-periodic-update
type: template
status: draft
description: "Coordinator & Workers: run a staged multi-chapter legal currency update across WikiJuris using two-track discovery, open and authenticated browser/library verification, disjoint per-chapter PRs into staging, non-drafter blind control audits, an editorial recommendation brief for flagged items, and one held release PR to main (main == deployed)."
tags: [textbook, wikijuris, workflow, content-pipeline, draft]
---

## Authority and Public Repository Boundaries

- `docs/agents/INSTRUCTIONS.md` governs editorial doctrine, neutral terminology (`Instructions > Core Principles`, avoiding loaded words such as `"piracy"` or `"theft"` for infringement), AGLC medium-neutral citations, and Jekyll block IAL callouts (`{: .example }`, `{: .warning }`, `{: .note }`, `{: .help }`).
- `nicsuzor/wikijuris` is a **public repository** where **`main` equals the live deployed textbook (`wikijuris.net`)**. Scrub every public commit, issue, and PR comment so only editorial prose and public citations enter the repository (keeping private paths, internal tracking IDs, working ledgers, and AI co-author trailers out).
- **Original expression rule**: Use treatises, loose-leaf services, law-firm updates, and agency guidance solely to locate candidate developments and verify topic coverage; record bare facts and citations only, and draft every textbook sentence from scratch from primary legal sources (rewriting even openly licensed agency first-person prose and comparison tables into neutral third-person text).

## Stage 1 — Two-Track Discovery, Baseline Case Inventory, and Cross-Book Scope (`fast` / `mid-tier` Swarm)

1. **Track 1A (Post-baseline development sweep)**: Sweep secondary sources (law-firm updates, IP/tech blogs, agency consultations, court/parliament news rather than primary statute or case databases) across topic strand by year, chapter and subtopic (splitting once when a chapter returns High Court decisions, amending Acts, or 3+ developments), and institutional bodies. Record queries and opened pages; re-run a 1-in-10 sample of empty jobs with varied phrasing, expanding to neighbouring empty jobs when more than one re-run yields items, and reconcile duplicates into one register.
2. **Track 1B (Baseline accuracy, case-box inventory, and non-IP reform audit)**: Audit every existing chapter line-by-line independently of post-baseline updates: check statutory section numbers against current compilations, capture cross-cutting non-IP reforms (court mergers, tribunal replacements, penalty-unit indexation, privacy/consumer/corporations schedules), compile a **complete inventory of pre-existing formal case citations and `{: .example }` case boxes** flagging unverified holdings and indirect print-report citations, repair dead links/media, and fix Markdown footnote and callout hygiene.
3. **Cross-book boundary check**: Map shared topics across sister books in `content/` (`ausip` vs `cyberlaw`) to use cross-references rather than duplicate shared intermediary or domain doctrine.

## Stage 2 — Triage and Multi-Layer Primary, Citator, and Loose-Leaf Verification (`mid-tier` Swarm + Authenticated Browser / Institutional Library Pass)

Classify register rows into Tier 1–2 (substantive fixes, updates, and short `ADD` blueprints) vs Tier 3–4 (watching brief/closed), verifying sources across two complementary layers while respecting anti-bot walls and access terms:

1. **Layer 2A (Open HTTP, APIs, and Isolated Headless Browser)**: Verify Commonwealth legislation via the Federal Register of Legislation API (`https://api.prod.legislation.gov.au/v1/titles('<ID>')`) and compiled texts — inspecting **amending-Act application/transitional cutoffs and uncommenced schedules** alongside current compilations — verify High Court PDFs (`hcourt.gov.au/sites/default/files/eresources/<year>/HCA/<no>.pdf`), state caselaw portals, treaty depositories, and public JS agency portals including **agency examination manuals' recent-update logs** (`manuals.ipaustralia.gov.au`).
2. **Layer 2B (Authenticated Browser & Institutional Library Pass)**: Using an authenticated browser session with institutional library access (spacing AustLII lookups 4–7 seconds apart and confirming each database's automated-access terms before reading without entering credentials in agent tools):
   - Read primary judgments and reports for anti-bot-gated courts, tribunals, and regulators (`austlii.edu.au`, `fedcourt.gov.au`, `aph.gov.au`, `copyrighttribunal.gov.au`, `oaic.gov.au`, `accc.gov.au`, `bailii.org`) and subscription print law reports (`IPR`, `FSR`, `RPC`, `CLR`, `FCR`, `NSWLR`, `AC`, `Ch`);
   - Run **subsequent-treatment legal citator checks** across both post-baseline candidates and **all pre-existing baseline case citations** to catch overruled, doubted, distinguished, or statutorily superseded holdings;
   - Sweep any gated institutional discovery portals skipped in Stage 1; and
   - Audit **loose-leaf services and legal encyclopedias** area-by-area against the register (recording bare facts/citations only, running in-sitting copying comparisons before closing each tab or marking `"not machine-checked"`, and having a non-reader verify net-new authorities at primary sources).
3. **Two-wave completion rule**: Where Stage 3 begins with open-surface Wave 1 edits in parallel with Layer 2B, land all Layer 2B readings and follow-on Wave 2 chapter pull requests on `<year>-update` and complete Stages 4–5 before final release sign-off (`main == deployed`).

## Stage 3 — Staging Branch and Disjoint Per-Chapter PRs (`mid-tier` Workers)

- Draft straight to current law on **one isolated branch and PR per modified chapter** targeting one staging branch (`<year>-update`, branched from `main`), keeping each branch scoped strictly to its own chapter file, verifying 4-space indentation against unintended Kramdown code blocks, and maintaining a cumulative per-chapter change ledger (`main` -> chapter PR head: `FIX`, `UPDATE`, `ADD`) outside `main`.

## Stage 4 — Non-Drafter Audit, Automated Build, and Blind Control (`flagship` Checkers)

1. **Independent non-drafter verification**: Fresh `flagship` auditors verify citation accuracy, majority-vs-concurrence pinpoints, transitional/prospective commencements, legal citator currency, and full-chapter internal coherence.
2. **Automated build, link, API, and headless DOM checks**: Run `bundle exec jekyll build`, `site_checks` link/footnote/fragment comparison against `main`, FRL API sweep, privacy/terminology scan, and headless browser DOM QA (`0` unintended `highlighter-rouge` blocks, intact tables, callout IAL classes, and paired footnote backlinks).
3. **Risk triage after full verification**: Fix every `DEFECT` on its chapter PR branch before merging into `<year>-update`; mark primary- and citator-verified routine edits `DEFAULT_ACCEPT`; reserve post-Layer-2B `FLAGGED` entries strictly for `ADD` subsections, substantial doctrinal rewrites, and open doctrinal/authority choices (filing external ambiguities as scrubbed GitHub issues).
4. **Blind 1-in-10 control sample**: Strip prior verdicts from a stratified 10% sample of `DEFAULT_ACCEPT` rows and run an independent blind `flagship` audit against full chapters and primary sources; **when more than 1 in 20 (`> 5%`) flips in any batch, re-check 100% of `DEFAULT_ACCEPT` rows in that batch with fresh non-drafter checkers before merging**.

## Stage 5 — Editorial Recommendation Brief and Unified Release Gate (`main == deployed`)

1. **Editorial recommendation brief (`flagship`)**: Synthesize all post-verification `FLAGGED` items and open doctrinal-choice issues across `<year>-update` into **one themed Editorial Recommendation Brief** setting out doctrinal context, strengths and trade-offs, exact `<year>-update` diff locations, and one concrete recommendation (`accept as drafted`, `tighten to specified wording`, or `cut / cross-link`) per item for the repository owner's academic-standard decision.
2. **Staging consolidation and unified go-live (`main == deployed`)**: Hold the single final `<year>-update` -> `main` PR until all waves, owner decisions on the Editorial Recommendation Brief, temporary working-file cleanup, full-book verification gates, and any `beta.wikijuris.net` preview (`wrangler deploy -e dev`, treated as public) complete on `<year>-update`. Squash-merging `<year>-update` into `main` (and deleting `<year>-update` after merge when staging carried temporary commits) is the go-live decision and expects immediate deployment (`bundle exec jekyll build && wrangler deploy -e wiki`) with the live commit SHA recorded.
