# 3. Context and Scope

## Business context

The repository turns one accounting textbook into study material. The input is a PDF. The outputs are chapter text files and a summary PDF. The repository does not name its users or any business owner.

## Technical context

The pipeline reads one local PDF and calls one external API. It writes files to the `pdf_extractor` folder.

```mermaid
flowchart LR
    Operator["Operator running the scripts"]
    Pipeline["PDF pipeline in pdf_extractor"]
    SourcePDF["Source PDF Accounting.doc.pdf"]
    Claude["Anthropic Messages API"]
    Fonts["macOS font files Supplemental folder"]
    Tokenizer["tiktoken cl100k_base encoding"]
    Outputs["Text JSON and PDF files on disk"]

    Operator -->|"runs stage scripts"| Pipeline
    SourcePDF -->|"read by PyMuPDF"| Pipeline
    Pipeline -->|"chapter text sent as prompt"| Claude
    Claude -->|"JSON summary text"| Pipeline
    Fonts -->|"registered by reportlab"| Pipeline
    Pipeline -->|"token counts"| Tokenizer
    Pipeline -->|"writes"| Outputs
```

## External interfaces

| Interface | Direction | Protocol or format | Code |
|-----------|-----------|--------------------|------|
| Source PDF | In | Local file read with PyMuPDF | `pdf_extractor/extract.py` |
| Anthropic Messages API | Out and in | HTTPS through the `anthropic` SDK | `pdf_extractor/generate_summaries_pdf.py` |
| Tokenizer | Local | `cl100k_base` from `tiktoken` (fetched on first use, inferred) | `pdf_extractor/optimize_chapters.py`, `pdf_extractor/generate_summaries_pdf.py` |
| Font files | In | TrueType files in the macOS Supplemental fonts folder | `pdf_extractor/generate_summaries_pdf.py` |
| Text and JSON files | In and out | UTF-8 text and JSON on disk | All stage scripts |
| Summary PDF | Out | A4 PDF via `reportlab` | `pdf_extractor/generate_summaries_pdf.py` |

## Scope

In scope: the scripts in `pdf_extractor`, the data they produce and the root notes.

Out of scope: the source textbook content, the accuracy of the textbook itself, and any hosting or web interface. None of these exist in the repository.
