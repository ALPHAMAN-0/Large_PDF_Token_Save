# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The date above is the date this record was written, not the date the decision was made.

## Context

The repository holds a Python pipeline that turns an accounting textbook PDF into chapter text and summaries. Some choices in the pipeline are not obvious from the code alone. Examples are the file-based stages, the summary cache and the PDF library. The root `ARCHITECTURE.md` and `README.md` describe what the pipeline does, but they do not record why. They also do not say which choices are still in force.

## Decision

We record architecture decisions as numbered Markdown files in `docs/adr`. We use the Nygard format from adr.github.io. An accepted ADR is never rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered

### Alternative 1: Keep decisions only in `ARCHITECTURE.md`

- **Pros**: One file. The file already exists at the repository root.
- **Cons**: It has no status, no date and no history. A reader cannot tell which choices are still in force.
- **Why not**: The root file describes the current layout. It does not separate accepted decisions from alternatives that were rejected. (inferred)

### Alternative 2: No decision records

- **Pros**: No extra files to maintain.
- **Cons**: The reasons for choices like the summary cache are lost once the author moves on.
- **Why not**: The pipeline has several choices that a future change could undo by accident. (inferred)

## Consequences

### Positive

- Each decision has a number, a status and a short rationale.
- Readers can see which choices were made on purpose.

### Negative

- Each new decision adds a file that someone must write and keep current.

### Risks

- Backfilled ADRs describe the code as it is now. They do not carry the original reasoning. Where the reason is not in the repo, the ADR marks it as inferred.
