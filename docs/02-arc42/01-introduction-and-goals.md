# 1. Introduction and Goals

This section says what the pipeline does, what matters most in its design, and who cares about it.

## Requirements overview

The pipeline takes one accounting textbook PDF and produces:

1. Raw text for each of the 24 chapters.
2. Cleaned text for each chapter, with exercises and page noise removed.
3. One structured summary per chapter, written by the Claude API.
4. A summary PDF with a cover, a table of contents and one section per chapter.

The main features are:

- Extracts every page of the source PDF to one text file, with a page marker before each page.
- Finds the 24 chapter starts from the `CHAPTER n` lines after the table of contents.
- Removes page numbers, exercise blocks, numeric table rows and multiple-choice options.
- Counts tokens before and after cleaning with the `cl100k_base` encoding.
- Summarises each chapter into a fixed JSON schema with `claude-sonnet-4-6`.
- Splits chapters above 6000 tokens into chunks, then merges the chunk summaries.
- Caches each chapter summary on disk, so reruns skip finished chapters.
- Renders the cached summaries into `pdf_extractor/Accounting_Chapter_Summaries.pdf`.

The full list with IDs and status is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Reliability | Reruns do not repeat paid work (inferred: the cache exists to avoid cost) | FR-08, FR-13, [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| 2 | Maintainability | Each stage output can be read and corrected before the next stage runs (see [ADR-0002](../04-adr/0002-file-based-pipeline-stages.md)) | FR-03, FR-04 |
| 3 | Performance efficiency | Each API request stays within a set token budget (`MAX_CHUNK_TOKENS`) | [NFR-01](../05-rtm/README.md#non-functional-requirements) (Partial) |
| 4 | Functional suitability (accuracy) | Summaries flag facts that need checking with `[VERIFY]` | [NFR-04](../05-rtm/README.md#non-functional-requirements) (Unverified) |

The code gives evidence for each goal, but the repository states no measured targets. The motivations marked (inferred) are reconstructed from the code.

## Stakeholders

| Role | Interest |
|------|----------|
| Operator | Runs the stages, supplies the source PDF and the API key, and reviews the output |
| Reader | Reads the summary PDF as quick references (inferred) |
| Reviewer | Checks the code and these docs before a change is merged |

No other stakeholders are named in the repository.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/optimize_chapters.py`
