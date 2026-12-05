# 3. Context and Scope

This section sets the boundary of the pipeline: who uses it, what it talks to, and what is outside its scope.

## Business context

| Actor / partner | What it sends to the pipeline | What it gets back |
|-----------------|-------------------------------|-------------------|
| Operator | The source PDF, the API key in the environment, and the command to run each stage | Raw text, cleaned chapters, JSON summaries and the summary PDF, for review |
| Reader | Nothing. Reads the output (inferred) | The summary PDF |
| Anthropic Messages API | Chapter text in a prompt with the JSON schema | A JSON reply for each request |

The repository does not name its users or any business owner. The business purpose is to turn one textbook into study material (inferred from the README).

## Technical context

| Interface | Protocol or format | Channel | Code |
|-----------|--------------------|---------|------|
| Source PDF | PDF file, read with PyMuPDF | Local file | `pdf_extractor/extract.py` |
| Raw text, chapters, cleaned chapters | UTF-8 text files | Local files | All stage scripts |
| Summary cache | JSON files, indent 2 | Local files | `pdf_extractor/generate_summaries_pdf.py` |
| Anthropic Messages API | JSON over HTTPS through the `anthropic` SDK. The key comes from `ANTHROPIC_API_KEY` | Internet | `pdf_extractor/generate_summaries_pdf.py` |
| Tokenizer | `cl100k_base` from `tiktoken` (the encoding may be downloaded on first use, inferred) | Local, with a possible first-run download | `pdf_extractor/optimize_chapters.py`, `pdf_extractor/generate_summaries_pdf.py` |
| Font files | TrueType files in the macOS Supplemental fonts folder | Local files | `pdf_extractor/generate_summaries_pdf.py` |
| Summary PDF | A4 PDF, built with `reportlab` | Local file | `pdf_extractor/generate_summaries_pdf.py` |

The diagram of these interfaces is [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

In scope: the scripts in `pdf_extractor`, the data they produce, and the root notes (`README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md`).

Out of scope:

- The content of the textbook and its accuracy.
- Any hosting, web interface or API server. None exists in the repository.
- Tests and builds. The repository has none.

**Evidence:** `README.md`, `pdf_extractor/extract.py`, `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/optimize_chapters.py`
