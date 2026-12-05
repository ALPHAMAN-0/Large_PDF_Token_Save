# Architecture Decision Records

This folder records the significant technical decisions of the PDF Extractor Pipeline in the [MADR 4.0](https://adr.github.io/madr/) format. Each file records one decision, its options and its outcome. Files are numbered and never deleted or renumbered. An accepted record is not rewritten: a changed decision gets a new record that supersedes the old one.

## Index

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-file-based-pipeline-stages.md) | Run the pipeline as file-based stages | accepted | 2026-06-01 |
| [0003](0003-claude-api-summaries-with-json-cache.md) | Summarise chapters with the Claude API into a JSON schema, with an on-disk cache | accepted | 2026-06-01 |
| [0004](0004-reportlab-for-summary-pdf.md) | Render the summary PDF with reportlab | accepted | 2026-06-01 |

Dates are the earliest git evidence for each decision. Records 0002 to 0004 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. The original reasoning was not recorded, so points marked `(inferred)` in those records are reconstructed.

The arc42 section that lists the decisions is [section 9](../02-arc42/09-architecture-decisions.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number, for example `0005-short-title.md`. Never reuse a number.
2. Fill in the sections. Set `status: proposed` while the decision is under review.
3. Include the new record in the same commit (or pull request) as the code change it describes.
4. When the decision is accepted, set `status: accepted`, add a row to the table above and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
5. To change an accepted decision, write a new record and set the old record's status to `superseded by ADR-NNNN`. Do not edit the rest of the old record.
