---
title: wf-wikijuris-periodic-update
type: template
status: draft
description: "Coordinator & Workers: run a staged multi-chapter legal currency update across WikiJuris using parallel discovery, three-surface primary verification, disjoint per-chapter PRs into a staging branch, non-drafter blind control audits, and one unified release PR to main (where main == deployed)."
tags: [textbook, wikijuris, workflow, content-pipeline, draft]
---

## Authority and Public Repository Boundaries

- `docs/agents/INSTRUCTIONS.md` is the sole authority on editorial doctrine, neutral terminology (`Instructions > Core Principles`, avoiding loaded words like `"piracy"` or `"theft"` for infringement), AGLC medium-neutral citations, and Jekyll block IAL callouts (`{: .example }`, `{: .warning }`, `{: .note }`, `{: .help }`).
- `nicsuzor/wikijuris` is a **public repository** where **`main` equals the live deployed textbook (`wikijuris.net`)**. Never commit private workspace paths, internal tracking IDs, working TSV ledgers, or AI co-author trailers. Post review summaries and open issues on GitHub without internal identifiers.
- **Original expression rule**: Use treatises, loose-leaf services, law-firm updates, and agency guidance solely to discover candidate developments and verify topic coverage. Record facts and legal citations only; draft every prose sentence from scratch from primary legal sources (rewriting even openly licensed agency first-person `"we/us"` text and comparison tables into neutral third-person textbook prose).

## Stage 1 — Two-Track Discovery and Cross-Book Scope (`fast` / `mid-tier` Swarm)

Run parallel bounded search jobs, logged into a master development register kept outside `main`:

1. **Track 1A (Post-baseline development sweep)**: Sweep secondary sources only (law-firm updates, IP/tech blogs, agency consultations, court/parliament news — not primary statute/case databases) across (a) topic strand × year, (b) chapter/subtopic (splitting dense chapters once when returning High Court decisions, amending Acts, or 3+ developments), and (c) institutional bodies (IP Australia, AGD, ALRC, PC, Parliament, DFAT, Federal Courts, ACCC/Treasury). Log queries and pages opened; re-run a 1-in-10 sample of empty jobs with varied phrasing, expanding to neighbouring empty jobs when more than one re-run yields items. Reconcile duplicates into one canonical register.
2. **Track 1B (Baseline accuracy and non-IP reform audit)**: Audit every existing chapter line-by-line independently of post-baseline legal updates: check statutory section numbers against current compilations, catch cross-cutting non-IP reforms (court mergers, tribunal replacements, penalty-unit indexation, privacy/corporations/consumer schedules), replace dead URLs or private/unavailable videos, and repair Markdown footnote hygiene (undefined markers, unused definitions, duplicate labels, glued callouts).
3. **Cross-book boundary check**: Map candidate topics against sister books in `content/` (`ausip` vs `cyberlaw`) to add cross-references rather than duplicating shared intermediary or domain doctrine.

## Stage 2 — Triage and Three-Surface Primary Verification (`mid-tier` Swarm + Human Queue)

Classify register rows into Tier 1–2 (substantive fixes, updates, and short `ADD` section blueprints) vs Tier 3–4 (watching brief/closed). Route primary-source reading across three surfaces without bypassing anti-bot guards or paywalls:

1. **Direct HTTP, APIs, and Official Compilations**: Verify Commonwealth legislation via the Federal Register of Legislation API (`https://api.prod.legislation.gov.au/v1/titles('<ID>')` for Acts/instruments; check Bills via page title) alongside compiled EPUBs/PDFs (`legislation.gov.au/<ID>/latest/text`); verify High Court judgments via direct `hcourt.gov.au/sites/default/files/eresources/<year>/HCA/<no>.pdf` links (avoiding generic `eresources.hcourt.gov.au/showCase/...` redirects); use official state caselaw portals and treaty depositories.
2. **Isolated Headless Browser**: Read public JS-rendered agency portals (`ipaustralia.gov.au`, practitioner boards) and verify rendered HTML DOM without relying on bare TLS clients when intermediate certificates are absent.
3. **Authenticated Browser / Library Queue**: Park Cloudflare-gated legal databases (`austlii.edu.au`, `fedcourt.gov.au`, `aph.gov.au`, `accc.gov.au`, `bailii.org`), paywalled print reports, and loose-leaf services in a deduplicated reading queue. Never certify an unseen pinpoint from snippets or memory; flag indirectly corroborated citation repairs and log unresolved baseline ambiguities as GitHub issues.

## Stage 3 — Staging Branch and Disjoint Per-Chapter PRs (`mid-tier` Workers)

- Create one staging branch from `main` (e.g. `<year>-update`) and draft straight to current law on **one isolated branch and PR per modified chapter** targeting `<year>-update` (`update-<year>/<book>-<chapter>` -> `<year>-update`). Keep each branch scoped strictly to its own chapter file so parallel workers merge without conflicts.
- Inspect 4-space indentation in prose or lists to avoid unintended `highlighter-rouge` code blocks in Kramdown.

## Stage 4 — Non-Drafter Audit, Automated Build, and Blind Control (`flagship` Checkers)

Build a cumulative per-chapter change ledger (`main` -> chapter PR head, categorizing every hunk as `FIX`, `UPDATE`, or `ADD`) stored outside the repository's `main` history:

1. **Independent non-drafter verification**: Assign each chapter batch to a fresh `flagship` auditor that neither discovered nor drafted it. Check exact citation, holding/statutory accuracy (distinguishing majority vs separate concurrences, prospective commencements, and exact statutory revocation/amendment objects), current-year legal currency, and a full-chapter read for internal coherence.
2. **Automated build, link, API, and headless DOM checks**: Build the site (`bundle exec jekyll build`), run footnote/link/fragment comparison against `main`, sweep every added `legislation.gov.au` ID against the FRL API, run privacy and loaded-terminology scans, and render every updated chapter in headless browser DOM QA (`0` unintended `highlighter-rouge` blocks, intact tables, callout IAL classes, and paired footnote backlinks).
3. **Explicit risk triage**: Mark clean primary-verified rows `DEFAULT_ACCEPT`; mark **every** `ADD` subsection, mixed hunk, indirectly corroborated or blocked-host citation, and editorial judgment call `FLAGGED` with a plain explanation. Fix any `DEFECT` directly on the chapter PR branch, rebuild, and re-verify before merging into staging.
4. **Blind 1-in-10 control sample**: Strip prior verdicts and notes from a stratified 10% sample of `DEFAULT_ACCEPT` rows and run an independent blind `flagship` check end-to-end against full chapters and primary sources. **Whenever more than 1 in 20 (`> 5%`) flips in any batch, re-check 100% of `DEFAULT_ACCEPT` rows in that batch with fresh non-drafter checkers before merging.**

## Stage 5 — Staging Consolidation, Beta Preview, and Single Unified Release PR (`main == deployed`)

1. Post scrubbed per-chapter review summaries (flagged item list, default-accept count, `0` defects) as PR comments and merge verified chapter PRs into `<year>-update`.
2. Verify `<year>-update` HEAD holds only intended textbook/doc diffs (remove any temporary discovery/working files), re-run the full-book Jekyll build, `site_checks` link/footnote walk, FRL API sweep, privacy scan, and headless DOM QA across the cumulative `main...<year>-update` diff, and preview on `beta.wikijuris.net` (`wrangler deploy -e dev`, noting `beta.wikijuris.net` is public) if requested.
3. Open **one final pull request** from `<year>-update` into `main` summarizing per-chapter counts, flagged items, open repository issues, and recommending squash-merge + post-merge deletion of `<year>-update` if staging history holds intermediate commits.
4. **Unified merge-and-deploy gate (`main == deployed`)**: All human review of flagged items and beta spot-checks complete on `<year>-update` *before* merging to `main`. Merging the final pull request into `main` is the go-live decision: immediately upon merge to `main`, run `bundle exec jekyll build && wrangler deploy -e wiki` to publish `wikijuris.net` and record the deployed `main` commit SHA.
