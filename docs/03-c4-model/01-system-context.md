# C4 Level 1: System Context, PDF Extractor Pipeline

This diagram shows the pipeline as one box, the people who use it and the external systems it calls. It is for everyone.

```mermaid
flowchart TB
    op(["<b>Operator</b><br/>[Person]<br/>Runs the scripts by hand and reviews the output"])
    reader(["<b>Reader</b><br/>[Person]<br/>Reads the summary PDF (inferred)"])
    sys["<b>PDF Extractor Pipeline</b><br/>[Software System]<br/>Turns one textbook PDF into chapter text, cleaned text, JSON summaries and a summary PDF"]
    api["<b>Anthropic Messages API</b><br/>[External System]<br/>Returns a JSON summary for each chapter request"]
    fonts["<b>macOS Font Files</b><br/>[External System]<br/>Arial and Courier New TrueType files used by the PDF"]

    op -->|"Runs the stage scripts in order using<br/>[command line, Python 3]"| sys
    sys -->|"Sends chapter text and reads JSON replies using<br/>[HTTPS, anthropic SDK]"| api
    sys -->|"Reads font files for the PDF using<br/>[TrueType, reportlab]"| fonts
    sys -->|"Produces the summary PDF for<br/>[PDF file]"| reader

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class op,reader c4person
    class sys c4system
    class api,fonts c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Operator | Person | Command line | Supplies the source PDF and the API key, runs the stages and reviews the output |
| Reader | Person | PDF viewer | Reads the summary PDF (inferred) |
| PDF Extractor Pipeline | Software system | Python 3 scripts | Converts the textbook PDF into text, cleaned chapters, JSON summaries and a PDF |
| Anthropic Messages API | External system | HTTPS, `anthropic` SDK | Produces each chapter summary from the chapter text |
| macOS Font Files | External system | TrueType files | Provide the Unicode-capable fonts for the summary PDF |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Operator | PDF Extractor Pipeline | Runs each stage script from the `pdf_extractor` folder | Command line |
| PDF Extractor Pipeline | Anthropic Messages API | Sends chapter text and receives JSON summaries | HTTPS, `anthropic` SDK |
| PDF Extractor Pipeline | macOS Font Files | Registers Arial and Courier New | TrueType, `reportlab` |
| PDF Extractor Pipeline | Reader | Delivers the summary PDF | PDF file |

The API key is read from the `ANTHROPIC_API_KEY` environment variable by the SDK. The key is not in the repository.

**Evidence:** `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/extract.py`, `README.md`, `ARCHITECTURE.md`
