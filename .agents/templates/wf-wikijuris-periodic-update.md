---
title: wf-wikijuris-periodic-update
type: template
status: draft
description: "Worker: run a five-stage multi-chapter legal currency update across WikiJuris using two-track discovery, open primary and public-web corroboration, disjoint chapter PRs with non-drafter blind control, paragraph-level prose and student-structure reviews, and one held staging PR (main == deployed)."
tags: [textbook, wikijuris, workflow, content-pipeline, draft]
---

## Authority, Public Repo, and Storage Boundaries

- `docs/agents/INSTRUCTIONS.md` governs editorial doctrine, neutral terminology, AGLC medium-neutral citations, and Jekyll block IAL callouts.
- `nicsuzor/wikijuris` is public and **`main` equals the live deployed textbook (`wikijuris.net`)**. Scrub every public commit, issue, and PR comment to editorial prose and public citations only, keeping private paths, internal tracking IDs, working ledgers, and AI co-author trailers out of the repository.
- **Coordination storage**: Store structured working databases (`.tsv`, `.json`), ledgers, and chapter packets in the private coordination repository rather than inside `nicsuzor/wikijuris` or as copies in knowledge-base markdown notes.
- **Original expression & access terms**: Use commentary solely to locate candidate developments; record bare facts and citations only, and draft every textbook sentence from scratch from open primary or corroborated public sources. Operate solely through open public routes and permitted access terms, keeping vendor credentials and challenge-gated or AI-barred databases outside agent workflows.

## Stage 1 — Two-Track Discovery, Baseline Inventory, and Cross-Book Scope (`fast` / `mid-tier`)

1. **Track 1A (Post-baseline sweep)**: Sweep open secondary sources by topic strand, year, chapter/subtopic, and institutional body; re-run a 1-in-10 sample of empty jobs with varied phrasing (expanding neighbours if >1 yields items) and reconcile into one register.
2. **Track 1B (Baseline audit)**: Audit every existing chapter line-by-line for statutory section accuracy, non-IP cross-cutting reforms, a complete inventory of pre-existing formal case citations and `{: .example}` boxes, dead links/media, and Markdown hygiene.
3. **Cross-book boundary**: Map shared topics across sister books in `content/` to use cross-references instead of duplicating shared doctrine.

## Stage 2 — Open Primary Verification and Public-Web Corroboration (`mid-tier` / `flagship`)

1. **Open primary layer**: Verify Commonwealth legislation and amending-Act application/transitional cutoffs via the Federal Register of Legislation (`legislation.gov.au`), open High Court PDFs (`hcourt.gov.au`), treaty depositories, and open agency examination manuals (`manuals.ipaustralia.gov.au`).
2. **Public-web corroboration**: Where primary judgments, tribunal decisions, or print reports sit behind anti-bot gates or barred vendor databases, corroborate holdings and currency across at least two independent non-mirror public sources (law-firm updates, specialist IP blogs, agency or parliament pages, university guides). Cite case name and medium-neutral citation only—including paragraph pinpoints solely when directly observed on an open primary text—and place any item with `<2` independent sources, factual/citation conflict, or doctrinal doubt on the **High-Risk Expert List**.

## Stage 3 — Staging Branch, Disjoint Chapter PRs, and Non-Drafter Blind Control (`mid-tier` / `flagship`)

1. **Disjoint drafting**: Draft straight to current law on one isolated branch and PR per modified chapter targeting `<year>-update` (branched from `main`), editing only the passages required by verified findings and checking Kramdown indentation.
2. **Non-drafter gates & blind control**: Fresh `flagship` auditors verify citation accuracy, statutory cutoffs, copying hygiene, automated `bundle exec jekyll build` + link/footnote/FRL API + privacy/terminology/trailer + headless DOM QA, and a stratified **1-in-10 blind control sample** of routine edits (re-checking 100% of any batch where `>5%` flip using fresh checkers). Fix every defect on its chapter branch before merging to `<year>-update`.

## Stage 4 — Frontier Paragraph-by-Paragraph Prose and Sanity Pass (`flagship`)

- Read every modified chapter paragraph-by-paragraph on `<year>-update` to repair awkward transitions, dangling placeholders, residual terminology or callout glitches, internal contradictions, and prose stiffness across waves before structural review.

## Stage 5 — Law-Student Structural Review, Expert Handover, and Held Release (`flagship`)

1. **Frontier student-structure review**: Audit every chapter on `<year>-update` from a law student's perspective, producing a **Student-Structure Roadmap** covering narrative flow, section proportion, cross-references, signposting, and accessibility while leaving settled black-letter law intact.
2. **Consolidated owner deliverables & held release (`main == deployed`)**: Hold the single `<year>-update` -> `main` PR until the repository owner resolves the **High-Risk Expert List**, **Editorial Recommendation Brief**, **Process Weak-Spot Summary**, and **Student-Structure Roadmap** (preview via `wrangler deploy -e dev`; squash-merge and immediately run `bundle exec jekyll build && wrangler deploy -e wiki` upon owner sign-off).
