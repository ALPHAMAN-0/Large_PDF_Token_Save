# ADR-0004: Render the summary PDF with reportlab

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the generated file `pdf_extractor/Accounting_Chapter_Summaries.pdf`.

## Context

The summaries are meant to be read as a document. The PDF needs a cover, a table of contents, a running footer with the chapter name and page number, and tables for definitions. The summary text uses Unicode characters, so the font must include them. The repository has no other renderer and no template files.

## Decision

We build the PDF with the `reportlab` Python library, using its platypus layout classes. The script registers the Arial and Courier New TrueType fonts from the macOS Supplemental fonts folder. It builds the document twice with `multiBuild` so the table of contents has page numbers.

## Alternatives Considered

### Alternative 1: Markdown only

- **Pros**: Reads well on GitHub. No extra library.
- **Cons**: No page layout and no table of contents.
- **Why not**: The code's deliverable is the PDF. A `pdf_extractor/chapters_summaries.md` file exists, but no script in the repository writes it. (inferred)

### Alternative 2: HTML rendered to PDF by a browser

- **Pros**: Styling with CSS.
- **Cons**: Adds a browser to the toolchain.
- **Why not**: No browser tooling appears in the repository. (inferred)

### Alternative 3: LaTeX

- **Pros**: Strong typography.
- **Cons**: A heavy toolchain for a single document.
- **Why not**: No LaTeX files appear in the repository. (inferred)

## Consequences

### Positive

- No external renderer is needed.
- The layout code and the content live in one file.

### Negative

- The font paths are fixed to macOS. The script does not run on a system without those font files. (inferred from the code)

### Risks

- A change to the macOS font location breaks the script.
- The `reportlab` version is not pinned, because the repository has no dependency file.
