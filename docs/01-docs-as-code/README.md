# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the code it describes, it is written in Markdown with Mermaid diagrams, it is versioned by git, and it changes in the same commit (or pull request) as the code. The owner commits straight to `main`, so "the same commit (or pull request) as the code change" is the rule.

## Principles

1. **Same repository, same change.** A code change that changes behaviour, structure or a decision updates the docs in the same commit (or pull request).
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files and no images of diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. The diagrams live in [`03-c4-model`](../03-c4-model/README.md), and arc42 links to them instead of copying them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the [RTM](../05-rtm/README.md). The ID never changes and is never reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** The docs describe the code as it is. Anything inferred is marked `(inferred)`. Outdated docs are a bug.
8. **No secrets.** The docs name environment variables, never their values.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The architecture, in 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New feature or user-visible behaviour | RTM: a new row. arc42 §6 if it adds an important flow |
| Feature removed | RTM: status `Removed` (keep the row). Remove it from arc42 and C4 |
| New or changed test | RTM: the Verification column |
| New library, model or external service | A new ADR. arc42 §4. C4 Level 2 |
| New external system or API | C4 Level 1. arc42 §3 |
| New script, or a change to a script's parts | C4 Level 2 and Level 3. arc42 §5 |
| New data file or change to a file name | C4 Level 2. arc42 §5 and §8 |
| Change to the chunk size, retry count or model | arc42 §8 and §10. RTM NFR rows. ADR-0003 if the decision changes |
| Deployment, run order or environment variable change | arc42 §7. C4 Deployment |
| New risk or shortcut taken | arc42 §11 |
| New domain term | arc42 §12 |

## Workflow

The owner commits straight to `main`. The steps are:

1. Change the code and the affected docs (table above) together.
2. For an architectural decision, copy [`../04-adr/template.md`](../04-adr/template.md) to the next number, set `status: proposed`, and include it in the same commit (or pull request).
3. Commit the code and the docs together. A reviewer reads both before the change is merged.
4. When the decision is accepted, the ADR status becomes `accepted`, and the ADR index and arc42 §9 list it.

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, with the next free number. Never reuse a number.
- Use the MADR template. Keep the record readable in about two minutes.
- Status flow: `proposed`, then `accepted` or `rejected`, and later `deprecated` or `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.
- Add the new ADR to the [ADR index](../04-adr/README.md) and to [arc42 §9](../02-arc42/09-architecture-decisions.md).

## Updating the RTM

- A new requirement gets a row with the next free `FR-` or `NFR-` number.
- Fill in Design (the arc42 or ADR link), Implementation (the source paths) and Verification (the test paths, or the words None (no automated test)).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so that diagrams render on GitHub and show their changes in review.
- Follow the C4 notation in [`../03-c4-model/README.md`](../03-c4-model/README.md). Every box has a name, a type, a technology and a one-line responsibility. Every arrow has a label.
- Use the same names for the same things on every page. The name list is in the C4 index.

## Style guide

- Plain English, short sentences, present tense.
- Relative links between docs files. Repository paths in backticks, for example `pdf_extractor/extract.py`.
- Mark anything not confirmed by code or a document as `(inferred)`.
- No secrets, no personal names, no email addresses and no phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist

- [ ] The docs affected by the change are updated (see the table above).
- [ ] A new decision has a new ADR, and no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM, with code and test paths.
- [ ] The diagrams still match the code, and the names are consistent.
- [ ] All links work, and every path in the RTM exists.
- [ ] No secrets and no personal data.

## Automated checks

The repository runs no checks on its docs. The checker used to write these docs is not part of the repository. Optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |
