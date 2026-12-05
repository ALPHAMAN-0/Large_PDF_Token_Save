# 5. Building Block View

## Level 1: pipeline stages and data

The pipeline has four main stages. Helper scripts read the same files to help a person tune the stages. The arrows show the order in which files are produced.

```mermaid
flowchart TD
    SourcePDF["Source PDF pdf_extractor Accounting.doc.pdf"]
    Extract["Extract stage pdf_extractor extract.py"]
    Output["Raw text pdf_extractor output.txt"]
    Helpers["Inspection helpers inspect_text find_headings find_chapters"]
    Split["Split stage pdf_extractor split_chapters.py"]
    Raw["Raw chapters pdf_extractor chapters"]
    Optimize["Clean stage pdf_extractor optimize_chapters.py"]
    Clean["Cleaned chapters pdf_extractor chapters_optimized"]
    Generate["Summary stage pdf_extractor generate_summaries_pdf.py"]
    Cache["Summary cache pdf_extractor summaries"]
    PDF["Summary PDF pdf_extractor Accounting_Chapter_Summaries.pdf"]

    SourcePDF --> Extract
    Extract --> Output
    Output --> Helpers
    Output --> Split
    Split --> Raw
    Raw --> Optimize
    Optimize --> Clean
    Clean --> Generate
    Generate --> Cache
    Cache --> PDF
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Extract stage | Reads each PDF page and writes one text file with page markers | `pdf_extractor/extract.py` |
| Inspection helpers | Print lines in ALL CAPS, `CHAPTER n` lines and headings. Used to tune the split. Not needed for a run | `pdf_extractor/inspect_text.py`, `pdf_extractor/find_headings.py`, `pdf_extractor/find_chapters.py` |
| Split stage | Finds `CHAPTER n` lines after line 1000 and writes one file per chapter | `pdf_extractor/split_chapters.py` |
| Clean stage | Removes page markers, page numbers, exercise blocks, numeric rows and option lines. Prints token counts | `pdf_extractor/optimize_chapters.py` |
| Summary stage | Summarises each cleaned chapter with Claude, caches the result, and renders the PDF | `pdf_extractor/generate_summaries_pdf.py` |
| Raw chapters | Output of the split stage | `pdf_extractor/chapters` |
| Cleaned chapters | Output of the clean stage and input of the summary stage | `pdf_extractor/chapters_optimized` |
| Summary cache | One JSON file per chapter | `pdf_extractor/summaries` |
| Summary PDF | Output of the summary stage | `pdf_extractor/Accounting_Chapter_Summaries.pdf` |
| Prompt notes | Manual prompt text. Not run by any script | `pdf_extractor/prompth.md` |
| Combined summary notes | Plain Markdown list of the 24 summaries. No script writes it | `pdf_extractor/chapters_summaries.md` |
| Root notes | Project notes that describe the pipeline. Not run | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md` |

## Level 2: summary stage

`pdf_extractor/generate_summaries_pdf.py` contains the largest block of logic. Its main parts are below.

```mermaid
flowchart TD
    Select["Select chapter files from chapters_optimized"]
    CacheCheck{"Cache file exists"}
    Count["Count tokens with tiktoken"]
    Size{"Above 6000 tokens"}
    Single["One API request with schema"]
    Chunks["Split into paragraph chunks"]
    ChunkCalls["One API request per chunk"]
    Merge["One synthesis request"]
    Parse["Parse JSON reply"]
    Write["Write JSON to summaries folder"]
    Render["Build PDF with reportlab"]

    Select --> CacheCheck
    CacheCheck -->|"yes"| Render
    CacheCheck -->|"no"| Count
    Count --> Size
    Size -->|"no"| Single
    Size -->|"yes"| Chunks
    Chunks --> ChunkCalls
    ChunkCalls --> Merge
    Single --> Parse
    Merge --> Parse
    Parse --> Write
    Write --> Render
```

| Part | Responsibility | Source path |
|------|----------------|-------------|
| Settings | Model name, chunk size, retry count and the JSON schema text | `pdf_extractor/generate_summaries_pdf.py` |
| `count_tokens`, `chunk_text` | Token count and paragraph-based chunking | `pdf_extractor/generate_summaries_pdf.py` |
| `_call_api`, `_parse_json` | API call with up to three attempts and JSON parsing | `pdf_extractor/generate_summaries_pdf.py` |
| `summarize_chapter` | Cache check, single or chunked summary, cache write | `pdf_extractor/generate_summaries_pdf.py` |
| `build_pdf` and helpers | Styles, cover, contents, footer and chapter sections | `pdf_extractor/generate_summaries_pdf.py` |
| `main` and `_parse_args` | Chapter filter and the `--pdf-only` switch | `pdf_extractor/generate_summaries_pdf.py` |

## Dependencies between blocks

- The clean stage depends on the split stage output.
- The summary stage depends on the clean stage output only. It does not read the raw chapters.
- No block imports another pipeline script.
