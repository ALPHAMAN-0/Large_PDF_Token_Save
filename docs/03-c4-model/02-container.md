# C4 Level 2: Container, PDF Extractor Pipeline

This diagram zooms into the pipeline. It shows the four stage scripts, the optional inspection scripts, the files that pass data from one stage to the next, and the two external systems. It is for technical readers. Each script runs by hand, and the files between the scripts are the only connection between them.

```mermaid
flowchart TB
    op(["<b>Operator</b><br/>[Person]"])
    reader(["<b>Reader</b><br/>[Person]"])
    api["<b>Anthropic Messages API</b><br/>[External System]"]
    fonts["<b>macOS Font Files</b><br/>[External System]"]

    subgraph boundary ["PDF Extractor Pipeline [Software System]"]
        srcpdf[("<b>Source PDF</b><br/>[Container: PDF file]<br/>Accounting.doc.pdf, supplied by the operator")]
        ext["<b>Extract Script</b><br/>[Container: Python, PyMuPDF]<br/>Writes every page as text with page markers"]
        rawtxt[("<b>Raw Text File</b><br/>[Container: UTF-8 text]<br/>output.txt")]
        split["<b>Split Script</b><br/>[Container: Python]<br/>Cuts the raw text at each CHAPTER line"]
        rawch[("<b>Raw Chapters</b><br/>[Container: UTF-8 text files]<br/>24 files in chapters")]
        clean["<b>Clean Script</b><br/>[Container: Python, tiktoken]<br/>Removes page noise, exercises and option lines"]
        cleanch[("<b>Cleaned Chapters</b><br/>[Container: UTF-8 text files]<br/>24 files in chapters_optimized")]
        summ["<b>Summary Script</b><br/>[Container: Python, anthropic, reportlab]<br/>Summarises chapters, caches JSON and renders the PDF"]
        cache[("<b>Summary Cache</b><br/>[Container: JSON files]<br/>24 files in summaries")]
        pdfout[("<b>Summary PDF</b><br/>[Container: PDF file]<br/>Accounting_Chapter_Summaries.pdf")]
        insp["<b>Inspection Scripts</b><br/>[Container: Python]<br/>Print lines and headings to help tune the split (optional)"]
    end

    op -->|"Runs each script by hand, in order"| ext
    srcpdf -->|"Read by<br/>[PyMuPDF]"| ext
    ext -->|"Writes<br/>[UTF-8 text]"| rawtxt
    rawtxt -->|"Read by<br/>[Python file I/O]"| split
    rawtxt -->|"Read by<br/>[Python file I/O]"| insp
    split -->|"Writes one file per chapter<br/>[UTF-8 text]"| rawch
    rawch -->|"Read by<br/>[Python file I/O]"| clean
    clean -->|"Writes<br/>[UTF-8 text]"| cleanch
    cleanch -->|"Read by<br/>[Python file I/O]"| summ
    summ -->|"Reads and writes<br/>[JSON files]"| cache
    summ -->|"Sends chapter text, receives JSON<br/>[HTTPS, anthropic SDK]"| api
    summ -->|"Reads font files<br/>[TrueType]"| fonts
    summ -->|"Writes<br/>[reportlab]"| pdfout
    pdfout -->|"Read by"| reader

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class op,reader c4person
    class srcpdf,ext,rawtxt,split,rawch,clean,cleanch,summ,cache,pdfout,insp c4container
    class api,fonts c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Operator | Person | Command line | Runs the scripts in order from `pdf_extractor` | n/a |
| Reader | Person | PDF viewer | Reads the summary PDF (inferred) | n/a |
| Source PDF | Data store | PDF file | The textbook, about 37 MB, supplied by the operator | `pdf_extractor/Accounting.doc.pdf` |
| Extract Script | Container | Python, PyMuPDF (`fitz`) | Writes every page of the source PDF with a `--- Page n ---` marker | `pdf_extractor/extract.py` |
| Raw Text File | Data store | UTF-8 text | All pages in one file, 2,581 page markers | `pdf_extractor/output.txt` |
| Split Script | Container | Python | Finds `CHAPTER n` lines after line 1000 and writes one file per chapter | `pdf_extractor/split_chapters.py` |
| Raw Chapters | Data store | UTF-8 text | One file per chapter, 24 in total | `pdf_extractor/chapters` |
| Clean Script | Container | Python, `tiktoken` | Removes noise and prints token counts before and after | `pdf_extractor/optimize_chapters.py` |
| Cleaned Chapters | Data store | UTF-8 text | Input of the summary stage, 24 in total | `pdf_extractor/chapters_optimized` |
| Summary Script | Container | Python, `anthropic`, `reportlab` | Summarises chapters, caches the JSON and renders the PDF (see [Level 3](03-component.md)) | `pdf_extractor/generate_summaries_pdf.py` |
| Summary Cache | Data store | JSON, indent 2 | One summary per chapter, reused on reruns | `pdf_extractor/summaries` |
| Summary PDF | Data store | PDF file | Cover, contents and one section per chapter | `pdf_extractor/Accounting_Chapter_Summaries.pdf` |
| Inspection Scripts | Container | Python | Print lines and headings to help tune the split. They write nothing | `pdf_extractor/inspect_text.py`, `pdf_extractor/find_headings.py`, `pdf_extractor/find_chapters.py` |
| Anthropic Messages API | External system | HTTPS, `anthropic` SDK | Returns JSON summaries | n/a |
| macOS Font Files | External system | TrueType | Arial and Courier New | `/System/Library/Fonts/Supplemental` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Operator | Extract Script | Runs the four stages in order, then the optional `--pdf-only` run | Command line |
| Source PDF | Extract Script | Read page by page | PyMuPDF |
| Extract Script | Raw Text File | Writes the text of all pages | UTF-8 |
| Raw Text File | Split Script | Reads all lines to find chapter starts | UTF-8 |
| Raw Text File | Inspection Scripts | Reads lines to print headings | UTF-8 |
| Split Script | Raw Chapters | Writes one file per chapter | UTF-8 |
| Raw Chapters | Clean Script | Reads each chapter in sorted order | UTF-8 |
| Clean Script | Cleaned Chapters | Writes the cleaned text | UTF-8 |
| Cleaned Chapters | Summary Script | Reads each chapter; the raw chapters are not used | UTF-8 |
| Summary Script | Summary Cache | Reads a cache hit, or writes a new summary | JSON |
| Summary Script | Anthropic Messages API | Sends one request per chunk, plus a merge request for long chapters | HTTPS, `anthropic` SDK |
| Summary Script | macOS Font Files | Registers the fonts | TrueType, `reportlab` |
| Summary Script | Summary PDF | Writes the PDF | `reportlab` |
| Summary PDF | Reader | Read as a document (inferred) | PDF |

**Evidence:** `pdf_extractor/extract.py`, `pdf_extractor/split_chapters.py`, `pdf_extractor/optimize_chapters.py`, `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/inspect_text.py`, `pdf_extractor/find_headings.py`, `pdf_extractor/find_chapters.py`
