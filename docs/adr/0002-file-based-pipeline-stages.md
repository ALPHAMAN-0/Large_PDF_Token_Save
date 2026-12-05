# ADR-0002: Run the pipeline as file-based stages

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the undated output files in `pdf_extractor`.

## Context

The source is one large textbook PDF. The root `README.md` says it has about 2,500 pages. Each processing step writes a file or folder that the next step reads: `pdf_extractor/output.txt`, `pdf_extractor/chapters`, `pdf_extractor/chapters_optimized` and `pdf_extractor/summaries`. The helper scripts `pdf_extractor/inspect_text.py`, `pdf_extractor/find_headings.py` and `pdf_extractor/find_chapters.py` read `pdf_extractor/output.txt` directly. They were used to tune the chapter detection by hand. The summary step makes paid API calls and takes much longer than the others, so it must not run again each time.

## Decision

We use a chain of standalone Python scripts in the `pdf_extractor` folder. Each script reads the files written by the step before it and writes its own output to disk. No script imports another pipeline script.

## Alternatives Considered

### Alternative 1: One script for all steps

- **Pros**: One command runs everything.
- **Cons**: A single step cannot be rerun on its own without changing the script.
- **Why not**: The summary step costs API calls and time. Reruns must skip the earlier steps. (inferred)

### Alternative 2: A workflow tool such as make or Airflow

- **Pros**: Declares dependencies between steps and skips stale work.
- **Cons**: Adds tooling for a small job.
- **Why not**: No such tool appears in the repository. (inferred)

### Alternative 3: Store chapters in a database

- **Pros**: Easy queries across chapters.
- **Cons**: Adds a store that a person cannot easily read or edit.
- **Why not**: The outputs are plain text that a person reads and corrects. (inferred)

## Consequences

### Positive

- Each stage can be inspected, edited and rerun.
- Intermediate files show what each step produced.

### Negative

- Each script builds its own relative paths, so most of them must run from the `pdf_extractor` folder.
- The order of the stages lives only in `README.md`. Nothing enforces it.

### Risks

- A stage can run on out-of-date input without any warning. For example, `pdf_extractor/chapters_optimized` can be older than `pdf_extractor/chapters`.
- See [section 11](../architecture/11-risks-and-technical-debt.md).
