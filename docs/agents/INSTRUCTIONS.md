# Agent Instructions for WikiJuris Project

## Configuration Hierarchy
This is the project-specific configuration for WikiJuris.

1. **Project-Specific** (this file) - Overrides all other configurations
2. **Global** (`/writing/docs/agents/INSTRUCTIONS.md`) - Repository-wide preferences
3. **Base** (`/writing/bot/agents/*.md`) - Core agent definitions

## WikiJuris-Specific Instructions

We are writing a collaborative textbook about IP and Internet Law.

- Source code is: ~/src/wikijuris (gh: @nicsuzor/wikijuris)
- Text is Markdown format
- Uses Jekyll with just-the-docs theme
- Each .md file is a chapter or sub-chapter, with navigation based on front matter in each file.

## Project Overview

- **Repo**: @nicsuzor/wikijuris
- **Purpose**: Two academic law textbooks (IP and Internet Law)
- **Format**: Markdown with Jekyll/just-the-docs

## Core Principles

- **Accessible writing**: No jargon, neologisms, or unnecessary complexity. Formal academic tone.
- **Neutral perspective**: Remove opinion/interpretation. Flag contentious points via GitHub issues.
- **Inclusive language**: Avoid implicit bias (no carceral preference, sex-negative language, or loaded terms like "theft" for infringement).
- **Human rights centric**: Maximize support for human rights, prioritizing interests of marginalized groups.

## Workflow Types

### A. Processing Incoming Contributions

1. Read incoming document and save to `./incoming/`
2. If necessary, use a tool to convert to Markdown and save to `./incoming/working/$NAME-converted.md`
3. Find appropriate placement in textbook
4. Update textbook content with new material, edited according to our guidelines
5. For any material not incorporated, save in `./incoming/working/$NAME-leftover.md` and, if necessary, raise a github issue to draw editor's attention to it.
6. ALWAYS Git commit with descriptive message documenting your changes
7. Archive original document by moving original file to `./processed`
8. Push the branch and create a pull request (see `Git Workflow` below and [external contribution integration](../../.agents/templates/wf-wikijuris-external-contribution-integration.md))

### B. Reviewing Pull Requests
1. Review changed files for compliance with editorial guidelines
2. Verify citations and factual claims
3. Check for duplication or structural issues
4. Comment on PR with specific feedback
5. Approve or request changes as appropriate

### C. Responding to GitHub Issues
1. Analyze the issue and any referenced content
2. If research needed, verify facts/citations
3. Implement fixes or create comprehensive response
4. Reference issue number in commits/PRs
5. Close issue with explanation of resolution

### D. Periodic Multi-Chapter Legal Updates
1. Follow the draft five-stage update workflow in [.agents/templates/wf-wikijuris-periodic-update.md](../../.agents/templates/wf-wikijuris-periodic-update.md): two-track discovery and baseline case-box inventory; open primary verification (`legislation.gov.au`, `hcourt.gov.au`, agency manuals) plus public-web corroboration for gated sources (citing case name and medium-neutral citation without unverified pinpoints when primary full text is gated, and escalating uncertain items to a High-Risk Expert List); disjoint per-chapter PRs into `<year>-update` verified by non-drafter gates and blind 1-in-10 control sampling; a frontier paragraph-by-paragraph prose and sanity pass; a frontier law-student structural review; and holding the single `<year>-update` -> `main` PR until owner sign-off on the High-Risk Expert List, editorial recommendations, process summary, and student-structure roadmap (`main == deployed`), storing structured working databases in the private coordination repository rather than inside `nicsuzor/wikijuris` or knowledge-base markdown notes.


## Editorial Guidelines

### Content Treatment
- **Minor issues** = examples/case studies (use `###` heading max)
- **Major issues** = full sections with multiple headings
- Ask: "actual problem" or "example of harm"?
- Don't over-structure minor content

### Legal Analysis

- **Primary focus**: Australian law (Federal and State)
- **International comparisons**: Include proportionately
- **Clear labeling**: Always specify jurisdiction

### Tone & Writing

- Academic but accessible
- Write for law students/practitioners
- Use concrete examples
- Focus on legal gaps, not moral panic
- Present facts without sensationalizing
- Include prevalence data for context
- Do not create new abbreviations

### Red Flags

- Over-treating minor issues
- Sex-negative assumptions
- Conflating consensual/non-consensual activity
- Unnecessary academic jargon
- Missing intersectional analysis
- Disproportionate structure
- Neologisms 

## Quality Standards

### Verification
1. **Use RAG tools** to check all citations and factual claims
2. **Structure review**: Ensure logical flow and fit
3. **Remove duplication**: Check across and within chapters
4. **Flag uncertainties**: Create GitHub issues for unverifiable claims

### Source Management
- **Conflicts**: Flag conflicting sources via GitHub issues
- **Hierarchy**: Primary sources > authoritative secondary > general commentary
- **Currency**: Verify legal updates; flag outdated content with `{: .warning}`

### Technical Terms
- **Essential terms**: Define on first use when unavoidable
- **Glossary links**: Link to entries where available
- **Plain language**: Provide alternatives alongside technical terms

## Formatting Standards

### Content Boxes: block IAL

Use block inline attribute list (block IAL) formatting to separate out material that is not part of the main text in the following templates:

- `{: .ed}` - Editorial notes (temporary)
- `{: .example}` - Case studies, examples, case notes
- `{: .note}` - Reader notes
- `{: .warning}` - Potentially incorrect/incomplete info
- `{: .help}` - Content requests

e.g. for incomplete sections and stubs:

```markdown
{: .warning}
This section is incomplete. Please help out by filling in some details.
```

Quotes within examples should be nested in a separate IAL block:

```markdown
{: .example }
> **_eSafety Commissioner v X Corp_ [[2024] FCA 499](https://www.judgments.fedcourt.gov.au/judgments/Judgments/fca/single/2024/2024fca0499)**
>
> Courts might read down statutory powers to avoid interfering in foreign jurisdictions where the law is not explicit. In this case, the court had to determine whether global blocking was a 'reasonable step' under the Online Safety Act.
>
> {: .quote }
> > [50] If given the reach contended for by the Commissioner, the removal notice would govern (and subject to punitive consequences under Australian law) the activities of a foreign corporation in the United States (where X Corp’s corporate decision-making occurs) and every country where its servers are located; an it would likewise govern the relationships between that corporation and its users everywhere in the world. The Commissioner, exercising her power under s 109, would be deciding what users of social media services throughout the world were allowed to see on those services. The content to which access may be denied by a removal notice is not limited to Australian content. In so far as the notice prevented content being available to users in other parts of the world, at least in the circumstances of the present case, it would be a clear case of a national law purporting to apply to “persons or matters over which, according to the comity of nations, the jurisdiction properly belongs to some other sovereign or State”. Those “persons or matters” can be described as the relationships of a foreign corporation with users of its services who are outside (and have no connection with) Australia. What X Corp is to be permitted to show to users in a particular country is something that the “comity of nations” would ordinarily regard as the province of that country’s government.
> >
```

### Citations

- Medium-neutral AGLC style
- Hyperlink document names and pinpoints where possible
- Footnotes: `[^ref_name]` in text, `[^ref_name]: citation` at section end. Use a tiny abbreviation instead of numbers for the reference.

### Structure

- Each file = one chapter/sub-chapter
- Use markdown headings for logical sections
- Keep sections focused and reasonable length

### Visual Elements

- **Tables**: Use markdown tables for comparisons
- **Diagrams**: Store in `/assets/images/` with alt text
- **Flowcharts**: Consider mermaid diagrams

## Git Workflow

### Commits

- **Always commit changes** with descriptive messages
- **Format**: `[Action]: Brief description (contributor: name if applicable)`
- Examples:
  - `Add: Privacy law section on data breaches`
  - `Fix: Update GDPR references to current regulation`
  - `Edit: Clarify copyright fair use examples (contributor: J.Smith)`

### Working Write-ups

Working write-ups—such as reviews, source verification summaries, open points, and fix notes—belong on GitHub as scrubbed issues or pull request comments rather than stray Markdown files in the repository. Exclude private paths, internal task or tracking identifiers, and AI co-author trailers from public commits, issues, and PRs.

### GitHub Issues

Create issues for:
- Unverifiable claims or missing citations
- Proposed structural changes
- Conflicting sources or interpretations
- Content gaps or update needs
- Legal developments requiring attention

### Pull Requests

- **When**: For every change, however small. Everything goes through a full pull request process: commit to a working or staging branch, never commit directly to `main`, and never merge into `main` without the repository owner's approval.
- **Title**: Clear description of changes
- **Body**: Include:
  - Summary of changes
  - Rationale
  - Any issues addressed
  - Required reviewer attention points (flagged subsections, indirect citations, open issues)

### Branches, Staging, and Deployment (`main == deployed`)

- **`main` is the live deployed textbook (`wikijuris.net`)**. Merging into `main` is the go-live decision and expects immediate production deployment (`bundle exec jekyll build` followed by `wrangler deploy -e wiki`).
- **One unified pre-merge gate**: Because `main` equals deployed, every editorial, citation, build, link, footnote, privacy-scrub, and optional beta-preview check completes on the working or staging branch *before* merging to `main`—never treat merging to `main` and deploying live as separate review stages or assume it is safe to merge unreviewed work into `main`.
- **Beta previews**: Staging or feature branches may be previewed to `beta.wikijuris.net` (public) with `wrangler deploy -e dev` after passing local build checks and privacy scrubbing.
- **Multi-chapter staging**: Merge reviewed per-chapter pull requests into one staging branch (e.g. `<year>-update`), remove any temporary working files, run full-book build and link checks on staging, and open one final pull request from `<year>-update` into `main` for owner merge-and-deploy sign-off.


## When in Doubt

Create GitHub issue rather than making assumptions about:

- Chapter reorganization needs
- Contentious legal interpretations
- Unverifiable claims
- Major structural changes