# 9. Architecture Decisions

Each significant decision is recorded as one MADR file in [`docs/04-adr`](../04-adr/README.md). The table lists them in number order. The dates are the earliest git evidence for each decision.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-file-based-pipeline-stages.md) | Run the pipeline as file-based stages | accepted | 2026-06-01 |
| [0003](../04-adr/0003-claude-api-summaries-with-json-cache.md) | Summarise chapters with the Claude API into a JSON schema, with an on-disk cache | accepted | 2026-06-01 |
| [0004](../04-adr/0004-reportlab-for-summary-pdf.md) | Render the summary PDF with reportlab | accepted | 2026-06-01 |

The template for new records is [`template.md`](../04-adr/template.md). The index with the steps for adding a record is [`README.md`](../04-adr/README.md).

**Evidence:** `docs/04-adr`, `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/extract.py`
