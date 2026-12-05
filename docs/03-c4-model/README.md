# C4 Model

The C4 model shows the architecture of the PDF Extractor Pipeline as a set of maps at different zoom levels, from the whole system down to its code. The pages in this folder are the single source for the diagrams. The [arc42 architecture sections](../02-arc42/README.md) link here instead of copying the diagrams.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The pipeline as one box, its operator, its reader and the external systems it uses | Everyone |
| 2 | [Container](02-container.md) | The scripts, the files they read and write, and how they connect | Technical readers |
| 3 | [Component](03-component.md) | The parts inside the Summary Script | Developers |
| 4 | [Code](04-code.md) | The fields of the summary JSON | Developers, where it helps |
| + | [Deployment](05-deployment.md) | Where the scripts run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

In this pipeline a "container" is a runnable script or a file that a script reads or writes. It is not a Docker container.

## Notation rules

1. Every element shows its name, its type in brackets, its technology and a one-line responsibility.
2. Every arrow points one way and has a label that says what happens and over which channel.
3. Every diagram has a heading that names its level and scope.
4. A diagram has about 20 elements at most.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM. The names are listed in the table below.
6. Only what exists is drawn. Each element and arrow is backed by code or by the README.

## Names used on every page

| Name | Type | Where it lives |
|------|------|----------------|
| Operator | Person | Runs the scripts by hand |
| Reader | Person | Reads the summary PDF (inferred: the README calls the summaries quick references) |
| PDF Extractor Pipeline | Software system | The `pdf_extractor` folder |
| Extract Script | Container | `pdf_extractor/extract.py` |
| Split Script | Container | `pdf_extractor/split_chapters.py` |
| Clean Script | Container | `pdf_extractor/optimize_chapters.py` |
| Summary Script | Container | `pdf_extractor/generate_summaries_pdf.py` |
| Inspection Scripts | Container | `pdf_extractor/inspect_text.py`, `find_headings.py`, `find_chapters.py` |
| Source PDF | Data store | `pdf_extractor/Accounting.doc.pdf` |
| Raw Text File | Data store | `pdf_extractor/output.txt` |
| Raw Chapters | Data store | `pdf_extractor/chapters` |
| Cleaned Chapters | Data store | `pdf_extractor/chapters_optimized` |
| Summary Cache | Data store | `pdf_extractor/summaries` |
| Summary PDF | Data store | `pdf_extractor/Accounting_Chapter_Summaries.pdf` |
| Anthropic Messages API | External system | Hosted API, called through the `anthropic` SDK |
| macOS Font Files | External system | `/System/Library/Fonts/Supplemental` |
| CLI Entry Point, Chapter Summariser, Token Chunker, API Client, PDF Renderer | Components | Inside the Summary Script (Level 3) |
