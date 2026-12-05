# Requirements Traceability Matrix

**Last reviewed:** 2026-12-05

## Where the requirements come from

The repository has no requirements document. The requirements below come from two places:

- `README.md` at the repository root, which lists the steps the pipeline performs. It is cited as `README.md` in the Source column.
- Code in `pdf_extractor`, which shows what each script does. Cited as `Inferred from code`.

Each status is based on reading the code only. No script was run, and no test exists.

## Status legend

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says, as far as static reading shows |
| `Partial` | Some of the requirement is in the code, or a file exists without the code that writes it |
| `Not implemented` | The requirement is described in the repository but the code does not do it |
| `Unverified` | Static reading cannot show whether the requirement is met, for example because it depends on a model's output |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Extract every page of the source PDF to one text file with page markers | `README.md` | [§5](../architecture/05-building-block-view.md) | `pdf_extractor/extract.py` | None (no automated test) | Implemented |
| FR-02 | Find the 24 chapter starts from the `CHAPTER n` headings after the contents pages | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-file-based-pipeline-stages.md) | `pdf_extractor/split_chapters.py`, `pdf_extractor/find_chapters.py` | None (no automated test) | Implemented |
| FR-03 | Write one raw text file per chapter | `README.md` | [§5](../architecture/05-building-block-view.md) | `pdf_extractor/split_chapters.py` | None (no automated test) | Implemented |
| FR-04 | Remove page markers, page numbers, exercise blocks, numeric rows and option lines from each chapter | `README.md` | [§5](../architecture/05-building-block-view.md) | `pdf_extractor/optimize_chapters.py` | None (no automated test) | Implemented |
| FR-05 | Report token counts for each chapter before and after cleaning | Inferred from code | [§6](../architecture/06-runtime-view.md) | `pdf_extractor/optimize_chapters.py` | None (no automated test) | Implemented |
| FR-06 | Produce a structured JSON summary for each chapter with the Claude API | `README.md`, Inferred from code | [§4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-07 | Split chapters above 6000 tokens into chunks and merge the chunk summaries into one | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-08 | Cache each chapter summary on disk and skip chapters that already have a cache file | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/summaries` | None (no automated test) | Implemented |
| FR-09 | Render a summary PDF with a cover, a table of contents and one section per chapter | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-reportlab-for-summary-pdf.md) | `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/Accounting_Chapter_Summaries.pdf` | None (no automated test) | Implemented |
| FR-10 | Rebuild the PDF from the cache without any API call (`--pdf-only`) | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-11 | Process only the selected chapters (`--chapters`) | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-12 | Provide a combined Markdown file with a short summary of each chapter | `README.md` (Files of interest) | [§5](../architecture/05-building-block-view.md) | `pdf_extractor/chapters_summaries.md` (file present, no script writes it) | None (no automated test) | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Keep each model request within 6000 tokens of chapter text (`MAX_CHUNK_TOKENS`) | Inferred from code | [§10](../architecture/10-quality-requirements.md), [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| NFR-02 | Retry a failed API call up to three attempts, with waits of 1 and 2 seconds | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| NFR-03 | Send summary requests with temperature 0 | Inferred from code | [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| NFR-04 | Mark uncertain facts in a summary with `[VERIFY]` | `pdf_extractor/prompth.md`, Inferred from code | [§10](../architecture/10-quality-requirements.md) | `pdf_extractor/generate_summaries_pdf.py` (prompt text only) | None (no automated test) | Unverified |
| NFR-05 | Check summaries against the source text after generation | `pdf_extractor/prompth.md` | [§10](../architecture/10-quality-requirements.md), [§11](../architecture/11-risks-and-technical-debt.md) | None in code. The checklist exists only in `pdf_extractor/prompth.md` | None (no automated test) | Not implemented |

## Coverage summary

- Requirements: 17 in total, 12 functional (FR) and 5 non-functional (NFR).
- With automated tests: 0 of 17. The repository has no test files.
- Implemented: 14 of 17.
- Partial: 1 (FR-12).
- Unverified: 1 (NFR-04).
- Not implemented: 1 (NFR-05).

## Gaps

### Requirements without tests

All 17 requirements have no automated test. The rules with the most effect on output are FR-04 (cleaning) and FR-06 (summary JSON). Both are candidates for the first tests.

### Documented features missing from the code

- FR-12: `pdf_extractor/chapters_summaries.md` is described as output, but no script writes it.
- NFR-05: the post-generation check in `pdf_extractor/prompth.md` is manual. The code does not run it.
- `README.md` lists optional next steps that have no code: a combined executive summary, slide deck or study notes, and keyword extraction or an index. These are not counted as requirements here.
- No dependency file exists, so the library versions that the code needs are not declared.
