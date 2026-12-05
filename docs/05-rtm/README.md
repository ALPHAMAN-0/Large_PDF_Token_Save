# Requirements Traceability Matrix

The repository has no requirements document. The requirements below come from the root `README.md`, which lists what the pipeline does, and from the code in `pdf_extractor`, which shows what each script does. They were traced against commit `01ccb1b` on 2026-12-06. Each status describes the code only, as read statically. No script was run and no test exists.

**Status legend:** `Implemented` (the code does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in the code) · `Unverified` (the code exists, but reading it cannot show whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Extract every page of the source PDF to one text file with page markers | `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L2](../03-c4-model/02-container.md) | `pdf_extractor/extract.py` | None (no automated test) | Implemented |
| FR-02 | Find the 24 chapter starts from the `CHAPTER n` lines after line 1000 | `README.md`, Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-file-based-pipeline-stages.md) | `pdf_extractor/split_chapters.py`, `pdf_extractor/find_chapters.py` | None (no automated test) | Implemented |
| FR-03 | Write one raw text file per chapter | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `pdf_extractor/split_chapters.py` | None (no automated test) | Implemented |
| FR-04 | Remove page markers, page numbers, exercise blocks, numeric rows and option lines from each chapter | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§11 R-07](../02-arc42/11-risks-and-technical-debt.md) | `pdf_extractor/optimize_chapters.py` | None (no automated test) | Implemented |
| FR-05 | Report token counts for each chapter before and after cleaning | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `pdf_extractor/optimize_chapters.py` | None (no automated test) | Implemented |
| FR-06 | Produce a structured JSON summary for each chapter with the Claude API | `README.md`, Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-07 | Split chapters above 6000 tokens into chunks and merge the chunk summaries into one | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-08 | Cache each chapter summary on disk and skip chapters that already have a cache file | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/summaries` | None (no automated test) | Implemented |
| FR-09 | Render a summary PDF with a cover, a table of contents and one section per chapter | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-reportlab-for-summary-pdf.md) | `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/Accounting_Chapter_Summaries.pdf` | None (no automated test) | Implemented |
| FR-10 | Rebuild the PDF from the cache without any API call (`--pdf-only`) | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-11 | Process only the selected chapters (`--chapters`) | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `pdf_extractor/generate_summaries_pdf.py` | None (no automated test) | Implemented |
| FR-12 | Provide a combined Markdown file with a short summary of each chapter | `README.md` (Files of interest) | [§5](../02-arc42/05-building-block-view.md) | `pdf_extractor/chapters_summaries.md` (the file exists, but no script writes it) | None (no automated test) | Partial |
| FR-13 | Regenerate a cached chapter summary when its JSON file cannot be parsed | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` (`summarize_chapter`) | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Keep each model request within 6000 tokens of chapter text (`MAX_CHUNK_TOKENS`) | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` (`chunk_text`) | None (no automated test) | Partial |
| NFR-02 | Retry a failed API call up to three attempts, with waits of 1 s and 2 s | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `pdf_extractor/generate_summaries_pdf.py` (`_call_api`) | None (no automated test) | Implemented |
| NFR-03 | Send summary requests with temperature 0 | Inferred from code | [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` (`_call_api`) | None (no automated test) | Implemented |
| NFR-04 | Mark uncertain facts in a summary with `[VERIFY]` | `pdf_extractor/prompth.md`, Inferred from code | [§10](../02-arc42/10-quality-requirements.md) | `pdf_extractor/generate_summaries_pdf.py` (system prompt only) | None (no automated test) | Unverified |
| NFR-05 | Check summaries against the source text after generation | `pdf_extractor/prompth.md` | [§10](../02-arc42/10-quality-requirements.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | None in code. The checklist exists only in `pdf_extractor/prompth.md` | None (no automated test) | Not implemented |
| NFR-06 | Read the Anthropic API key from the environment, and keep it out of the repository | Inferred from code | [§8 Authentication and secrets](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | `pdf_extractor/generate_summaries_pdf.py` (`anthropic.Anthropic()`) | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 19 (13 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 15 / 2 / 1 / 1 / 0 |

## Gaps

### No automated test

All 19 requirements have no automated test. The repository has no test files. The rules with the most effect on output are FR-04 (cleaning) and FR-06 (summary JSON). Both are the first candidates for tests.

### Partial or not implemented

- **NFR-01 (Partial):** `chunk_text` splits only between blank lines. A single paragraph above 6000 tokens stays whole, so its chunk is larger than the limit. The merge request (`_SYNTHESIS_TEMPLATE`) sends all partial summaries at once, and the code does not bound it.
- **FR-12 (Partial):** `pdf_extractor/chapters_summaries.md` is described as output, but no script writes it.
- **NFR-05 (Not implemented):** the post-generation check in `pdf_extractor/prompth.md` is manual. The code does not run it.

### Unverified

- **NFR-04:** the code asks the model to add `[VERIFY]` marks. Reading the code cannot show whether the model adds them, and the code does not count them.

### Documented but not in the code

- `README.md` lists optional next steps (a combined executive summary, slide deck or study notes, and keyword extraction or an index). These are not counted as requirements here, because no code exists for them.
- No dependency file exists, so the library versions that the code needs are not declared.
