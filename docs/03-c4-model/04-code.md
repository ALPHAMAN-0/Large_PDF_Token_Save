# C4 Level 4: Code, summary data model

The repository has no classes for its domain. This page shows the one data structure that has clear fields: the JSON object that the model returns for each chapter and that the Summary Script caches and renders. Only the fields that the code reads or writes are listed. The field names are the ones in `JSON_SCHEMA` in `pdf_extractor/generate_summaries_pdf.py`.

```mermaid
classDiagram
    class ChapterFile {
        +string stem
        +string text
    }
    class ChapterSummary {
        +string executiveSummary
        +list keyTopics
        +dict importantDefinitions
        +list accountingTreatments
        +list criticalFormulas
        +string illustrativeExample
        +list disclosurePresentationNotes
        +list potentialPitfalls
        +string notesLimitations
        +list sources
    }
    ChapterFile "1" --> "1" ChapterSummary : cached as JSON named after stem
```

## Elements

| Element | Fields | Notes |
|---------|--------|-------|
| `ChapterFile` | `stem`, `text` | A file in `pdf_extractor/chapters_optimized`. The stem, for example `chapter_01_Financial_Reporting_and_Accoun`, is the cache key |
| `ChapterSummary` | Ten fields, listed above | The JSON object returned by the model, or the merged object from several chunks. `importantDefinitions` maps each term to its definition. The renderer also accepts a list of `term: definition` strings |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| `ChapterFile` | `ChapterSummary` | One summary per chapter file, stored at `pdf_extractor/summaries/<stem>.json` | JSON |

The model's reply is not validated against the schema. The code only checks that it parses as JSON (`_parse_json`). A missing key does not stop the PDF Renderer. It reads each key with a default (`""` or `[]`), so the section is empty in the PDF.

**Evidence:** `pdf_extractor/generate_summaries_pdf.py` (`JSON_SCHEMA`, `summarize_chapter`, `build_pdf`), `pdf_extractor/summaries`
