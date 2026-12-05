# 1. Introduction and Goals

## Purpose

This repository holds a set of Python scripts. They turn one accounting textbook PDF into:

1. Raw text for each of the 24 chapters.
2. Cleaned text for each chapter, with exercises and page noise removed.
3. One structured summary per chapter, written by the Claude API.
4. A summary PDF with a cover, a table of contents and one section per chapter.

The scripts live in the `pdf_extractor` folder. The root `README.md` describes the same pipeline.

## Key features

- Extracts every page of the source PDF to one text file, with page markers.
- Finds the 24 chapter starts from the `CHAPTER n` headings.
- Removes page numbers, exercise blocks, numeric table rows and multiple-choice options.
- Counts tokens before and after cleaning with the `cl100k_base` encoding.
- Summarises each chapter into a fixed JSON schema with `claude-sonnet-4-6`.
- Splits chapters above 6000 tokens into chunks, then merges the chunk summaries.
- Caches each chapter summary on disk, so reruns skip finished chapters.
- Renders the cached summaries into `pdf_extractor/Accounting_Chapter_Summaries.pdf`.

## Quality goals

| Priority | Goal | Where it shows in the code |
|----------|------|----------------------------|
| 1 | Reruns do not repeat paid work | Summary cache in `pdf_extractor/generate_summaries_pdf.py` |
| 2 | Every stage can be inspected | Plain text and JSON files between stages, see [ADR-0002](../adr/0002-file-based-pipeline-stages.md) |
| 3 | Each API request stays within a set size | `MAX_CHUNK_TOKENS` in `pdf_extractor/generate_summaries_pdf.py` |
| 4 | Summaries flag facts that need checking | `[VERIFY]` rule in the system prompt of `pdf_extractor/generate_summaries_pdf.py` |

## Stakeholders

| Role | Interest |
|------|----------|
| Person who runs the scripts | Runs the stages, supplies the source PDF and the API key |
| Readers of the summary PDF | Use the summaries as study notes (inferred) |
| Reviewers of this repository | Check the code and the docs before a change is merged |

No other stakeholders are named in the repository.
