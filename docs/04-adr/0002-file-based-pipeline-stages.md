---
status: accepted
date: 2026-06-01
decision-makers: project maintainers
---

# Run the pipeline as file-based stages

## Context and Problem Statement

The source is one accounting textbook PDF of about 2,500 pages. Its text must be cut into 24 chapters, cleaned and summarised. The summary step makes paid API calls and takes much longer than the other steps, so it must not repeat on every run. How should the steps be connected?

## Decision Drivers

* The summary step costs money and time and must not repeat on reruns.
* A person must be able to read and correct the intermediate text.
* The job is small, so few extra tools should be needed.

## Considered Options

* A chain of standalone Python scripts that pass files (chosen)
* One script for all steps
* A workflow tool such as make or Airflow
* Chapters stored in a database

## Decision Outcome

Chosen option: "A chain of standalone Python scripts that pass files", because each stage can be inspected, edited and rerun on its own, and a rerun can skip the paid summary work.

### Consequences

* Good, because each stage writes a file or folder that a person can read: `pdf_extractor/output.txt`, `pdf_extractor/chapters`, `pdf_extractor/chapters_optimized` and `pdf_extractor/summaries`.
* Good, because the summary stage can be rerun without repeating the earlier stages.
* Bad, because each script builds its own relative paths, so most of them must run from the `pdf_extractor` folder.
* Bad, because the order of the stages is written only in `README.md`. Nothing enforces it.
* Bad, because a stage can run on out-of-date input with no warning. For example, `pdf_extractor/chapters_optimized` can be older than `pdf_extractor/chapters`.

### Confirmation

Each script reads the files written by the step before it. No script in `pdf_extractor` imports another pipeline script. A reviewer checks the imports of any new script against this rule.

## Pros and Cons of the Options

### One script for all steps

* Good, because one command runs everything.
* Bad, because a single step cannot be rerun without editing the script, and the paid summary step would then run again (inferred).

### A workflow tool such as make or Airflow

* Good, because it declares the dependencies between steps and skips stale work.
* Bad, because it adds tooling for a small job. No such tool appears in the repository (inferred).

### Chapters stored in a database

* Good, because it allows queries across chapters.
* Bad, because a person cannot easily read or edit the data. The outputs are plain text that a person reads and corrects (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `pdf_extractor/extract.py`, `pdf_extractor/split_chapters.py`, `pdf_extractor/optimize_chapters.py`, `pdf_extractor/inspect_text.py`, `pdf_extractor/find_headings.py`, `pdf_extractor/find_chapters.py`, and the commit `b38a369` (2026-06-01) that added the first scripts. The original reasoning was not recorded; points marked (inferred) are reconstructed.
