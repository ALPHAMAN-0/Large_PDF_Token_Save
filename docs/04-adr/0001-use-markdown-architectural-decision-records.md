---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The pipeline in `pdf_extractor` makes choices that the code does not explain: file-based stages, the summary cache and the PDF library. The root `ARCHITECTURE.md` and `README.md` describe what the pipeline does, but they do not record why, and they do not say which choices still hold. How should decisions be recorded so that they stay next to the code and can be reviewed?

## Decision Drivers

* Each decision needs a number, a status and a date.
* Records must live in the repository and change together with the code.
* Options and reasons must be kept, not only the outcome.

## Considered Options

* MADR 4.0 Markdown records in `docs/04-adr/`
* Nygard-style short records (the format of the first record, written on 2026-12-05)
* Decisions kept only in `ARCHITECTURE.md`
* No written records

## Decision Outcome

Chosen option: "MADR 4.0 Markdown records in `docs/04-adr/`", because it is plain Markdown in the repository, it has a standard place for options and trade-offs, and it shows which decisions are still accepted.

### Consequences

* Good, because each significant decision has a numbered, dated and reviewable record.
* Good, because a new reader can see which choices were deliberate.
* Bad, because each significant change needs one more document to write and keep current.
* Bad, because backfilled records describe the code as it is now. The original reasoning is often missing (inferred).

### Confirmation

A change that alters the pipeline design comes with a new ADR. The [ADR index](README.md) lists every record in this folder, and a reviewer checks that the index is complete.

## Pros and Cons of the Options

### MADR 4.0 Markdown records in `docs/04-adr/`

* Good, because the template has fixed sections for context, options and outcome.
* Good, because the front matter holds `status` and `date` in a form that tools can read.
* Bad, because the template is longer than a short record.

### Nygard-style short records

* Good, because a record fits on one screen.
* Bad, because the status and date were written as bold lines, not as fields, so no consistent format exists for them (inferred).

### Decisions kept only in `ARCHITECTURE.md`

* Good, because there is only one file, and it already exists at the repository root.
* Bad, because it has no status and no date, so a reader cannot tell which choices are still in force.
* Bad, because the root file describes the current layout and does not separate accepted decisions from rejected alternatives (inferred).

### No written records

* Good, because nothing extra needs maintaining.
* Bad, because the reasons for choices such as the summary cache are lost once the author moves on (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`, `ARCHITECTURE.md`, `docs/04-adr/README.md`. The date is the earliest git evidence: the commit `01ccb1b` that added the first records is dated 2026-12-05. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. MADR: https://adr.github.io/madr/
