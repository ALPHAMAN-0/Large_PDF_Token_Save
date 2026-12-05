# 4. Solution Strategy

## Key choices

| Area | Choice | Why | Record |
|------|--------|-----|--------|
| Structure | Chain of standalone scripts that pass files | Each stage can be inspected and rerun | [ADR-0002](../adr/0002-file-based-pipeline-stages.md) |
| Summaries | Claude API with `claude-sonnet-4-6`, JSON schema, `temperature=0` | Fixed output shape for every chapter | [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) |
| Long chapters | Token-based chunking at 6000 tokens, then a merge call | Keeps each request within a set size | [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) |
| Reruns | One JSON cache file per chapter | Avoids paid API calls on reruns | [ADR-0003](../adr/0003-claude-api-summaries-with-json-cache.md) |
| PDF output | `reportlab` platypus layout | Cover, contents and footer without an external renderer | [ADR-0004](../adr/0004-reportlab-for-summary-pdf.md) |
| Cleaning | Regular expressions that skip matching lines | Simple and quick, no model needed | [Section 5](05-building-block-view.md) |
| Chapter detection | Match `CHAPTER n` lines after line 1000 | Skips the table of contents | [Section 5](05-building-block-view.md) |
| Decision records | Nygard ADRs in `docs/adr` | Keeps the reasons next to the code | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Structure

The repository has no runtime server. Each stage is a script that the operator runs by hand, in order. The order is written in `README.md`.

## Quality approach

- Reruns are cheap because of the cache.
- Errors stop the run. No stage retries across stages.
- Accuracy of the summaries depends on the model and on the manual check described in `pdf_extractor/prompth.md`. The code does not check the summaries against the source text.

## Technology stack

| Concern | Library or tool | Evidence |
|---------|-----------------|----------|
| PDF text | PyMuPDF (`fitz`) | `pdf_extractor/extract.py` |
| Token counts | `tiktoken` | `pdf_extractor/optimize_chapters.py` |
| LLM calls | `anthropic` | `pdf_extractor/generate_summaries_pdf.py` |
| PDF output | `reportlab` | `pdf_extractor/generate_summaries_pdf.py` |
| Language | Python | All `.py` files |
