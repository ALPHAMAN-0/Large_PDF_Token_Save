# 4. Solution Strategy

This section names the main choices, why they were made, and where each one is recorded.

## Key choices

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| The pipeline must be inspectable and rerunnable stage by stage | A chain of standalone scripts that pass files on disk | [ADR-0002](../04-adr/0002-file-based-pipeline-stages.md) |
| Summaries need the same fields for every chapter | The Claude API with `claude-sonnet-4-6`, a JSON schema in the prompt and `temperature=0` | [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) |
| Long chapters must stay within a request budget | Token-based chunking at 6000 tokens, then one merge request | [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) |
| Reruns must not repeat paid calls | One JSON cache file per chapter, checked before each API call | [ADR-0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) |
| The summary PDF needs a cover, contents and footer | The `reportlab` platypus layout, built twice for page numbers in the contents | [ADR-0004](../04-adr/0004-reportlab-for-summary-pdf.md) |
| Cleaning must be quick and needs no model | Regular expressions that skip matching lines | [§5](05-building-block-view.md) |
| The chapter search must skip the table of contents | Match `CHAPTER n` lines after line 1000 | [§5](05-building-block-view.md) |
| Decisions must stay next to the code | MADR records in `docs/04-adr` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## Structure

The repository has no runtime server. Each stage is a script that the operator runs by hand, in the order given in `README.md`. Nothing runs in the background, and no stage starts another.

## Quality approach

- Reruns are cheap because of the cache (FR-08, FR-13).
- Errors stop the run. A failed API call is retried within the call (NFR-02). No stage retries across stages.
- The accuracy of the summaries depends on the model and on the manual check in `pdf_extractor/prompth.md`. The code does not check the summaries against the source text (NFR-05).

## Technology stack

| Concern | Library or tool | Evidence |
|---------|-----------------|----------|
| PDF text | PyMuPDF (`fitz`) | `pdf_extractor/extract.py` |
| Token counts | `tiktoken` (`cl100k_base`) | `pdf_extractor/optimize_chapters.py`, `pdf_extractor/generate_summaries_pdf.py` |
| LLM calls | `anthropic` SDK | `pdf_extractor/generate_summaries_pdf.py` |
| PDF output | `reportlab` | `pdf_extractor/generate_summaries_pdf.py` |
| Language | Python 3 | All `.py` files |

**Evidence:** `pdf_extractor/extract.py`, `pdf_extractor/optimize_chapters.py`, `pdf_extractor/generate_summaries_pdf.py`, `README.md`
