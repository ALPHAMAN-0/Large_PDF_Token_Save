---
status: accepted
date: 2026-06-01
decision-makers: project maintainers
---

# Render the summary PDF with reportlab

## Context and Problem Statement

The chapter summaries are meant to be read as a document. The PDF needs a cover, a table of contents, a running footer with the chapter name and page number, and tables for definitions. The summary text uses Unicode characters, so the font must include them. The repository has no template files and no other renderer. Which tool should build the PDF?

## Decision Drivers

* The result must be a PDF with a cover, a contents page and page numbers.
* Unicode characters in the summaries must render.
* The toolchain should stay small.

## Considered Options

* The `reportlab` Python library with its platypus layout classes (chosen)
* Markdown only
* HTML rendered to PDF by a browser
* LaTeX

## Decision Outcome

Chosen option: "The `reportlab` Python library with its platypus layout classes", because it builds the layout in Python with no external renderer, and the layout code and the content live in one file, `pdf_extractor/generate_summaries_pdf.py`.

The script registers the Arial and Courier New TrueType fonts from the macOS Supplemental fonts folder. It builds the document twice with `multiBuild`, so that the table of contents has page numbers.

### Consequences

* Good, because no external renderer is needed.
* Good, because the layout code and the content live in one file.
* Bad, because the font paths are fixed to macOS. The script does not run on a system without those font files (inferred from the code).
* Bad, because a change to the macOS font location breaks the script.
* Bad, because the `reportlab` version is not pinned. The repository has no dependency file.

### Confirmation

`build_pdf` in `pdf_extractor/generate_summaries_pdf.py` is the only code that writes `pdf_extractor/Accounting_Chapter_Summaries.pdf`. A reviewer checks that a new renderer, if one is added, is recorded in a new ADR.

## Pros and Cons of the Options

### Markdown only

* Good, because it reads well on GitHub and needs no extra library.
* Bad, because it has no page layout and no table of contents.
* Bad, because the deliverable of the code is the PDF. A file `pdf_extractor/chapters_summaries.md` exists, but no script in the repository writes it (inferred).

### HTML rendered to PDF by a browser

* Good, because styling can use CSS.
* Bad, because it adds a browser to the toolchain. No browser tooling appears in the repository (inferred).

### LaTeX

* Good, because the typography is strong.
* Bad, because it is a heavy toolchain for one document. No LaTeX files appear in the repository (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `pdf_extractor/generate_summaries_pdf.py` (font registration and `build_pdf`), `pdf_extractor/Accounting_Chapter_Summaries.pdf`, and the commit `d484b52` (2026-06-01) that added the script. The original reasoning was not recorded; points marked (inferred) are reconstructed.
