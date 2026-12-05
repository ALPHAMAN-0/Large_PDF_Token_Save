# C4 Level 3: Component, Summary Script

This diagram zooms into the Summary Script, the largest part of the pipeline (about 500 lines). It is for developers. The other stage scripts are short, single-purpose files, so they have no component diagram: each is a script of 100 lines or fewer, with its logic in a few top-level statements and loops.

```mermaid
flowchart TB
    op(["<b>Operator</b><br/>[Person]"])
    api["<b>Anthropic Messages API</b><br/>[External System]"]
    cache[("<b>Summary Cache</b><br/>[Container: JSON files]")]
    cleanch[("<b>Cleaned Chapters</b><br/>[Container: text files]")]
    pdfout[("<b>Summary PDF</b><br/>[Container: PDF file]")]

    subgraph boundary ["Summary Script [Container: Python]"]
        cli["<b>CLI Entry Point</b><br/>[Component: argparse]<br/>Reads --chapters and --pdf-only and selects the chapter files"]
        summ["<b>Chapter Summariser</b><br/>[Component: summarize_chapter]<br/>Checks the cache, summarises one chapter and writes the cache"]
        chunk["<b>Token Chunker</b><br/>[Component: count_tokens, chunk_text]<br/>Counts tokens and splits long chapters at blank lines"]
        client["<b>API Client</b><br/>[Component: _call_api, _parse_json]<br/>Calls the Messages API up to three times and parses the JSON reply"]
        pdfr["<b>PDF Renderer</b><br/>[Component: build_pdf]<br/>Builds the cover, contents, footer and one section per chapter"]
    end

    op -->|"Runs with --chapters or --pdf-only"| cli
    cli -->|"Passes each selected chapter to"| summ
    cli -->|"Reads cache directly when --pdf-only is set"| cache
    cli -->|"Passes the summaries to"| pdfr
    summ -->|"Reads the chapter from"| cleanch
    summ -->|"Counts and splits text using"| chunk
    summ -->|"Requests summaries through"| client
    summ -->|"Reads and writes the JSON cache"| cache
    client -->|"Sends requests and receives JSON<br/>[HTTPS]"| api
    pdfr -->|"Writes the PDF using<br/>[reportlab]"| pdfout

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class op c4person
    class cleanch,cache,pdfout c4container
    class cli,summ,chunk,client,pdfr c4component
    class api c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| CLI Entry Point | Component | `argparse` | Reads `--chapters` (`all`, one number or a comma list) and `--pdf-only`. Exits with a message when no chapter file matches | `pdf_extractor/generate_summaries_pdf.py` (`main`, `_parse_args`, `_chapter_files`) |
| Chapter Summariser | Component | Python functions | Returns a cached summary, or counts tokens, sends one request or a chunked set, and writes the cache file | `pdf_extractor/generate_summaries_pdf.py` (`summarize_chapter`, `_user_prompt`, `_SYNTHESIS_TEMPLATE`) |
| Token Chunker | Component | `tiktoken` (`cl100k_base`) | Counts tokens, and splits any chapter above `MAX_CHUNK_TOKENS` (6000) into paragraph chunks | `pdf_extractor/generate_summaries_pdf.py` (`count_tokens`, `chunk_text`) |
| API Client | Component | `anthropic` SDK | Sends each request with `max_tokens=2000` and `temperature=0`, retries up to `MAX_RETRIES` (3) times with waits of 1 s and 2 s, and parses the JSON reply after removing any code fence | `pdf_extractor/generate_summaries_pdf.py` (`_call_api`, `_parse_json`) |
| PDF Renderer | Component | `reportlab` | Registers the fonts, builds the cover, contents, footer and sections, and builds the document twice so the contents have page numbers | `pdf_extractor/generate_summaries_pdf.py` (`build_pdf`, `_make_styles`, `_draw_footer`, `_SummaryDoc`) |
| Summary Cache | Data store | JSON | One file per chapter stem | `pdf_extractor/summaries` |
| Cleaned Chapters | Data store | UTF-8 text | Input of the Chapter Summariser | `pdf_extractor/chapters_optimized` |
| Summary PDF | Data store | PDF file | Output of the PDF Renderer | `pdf_extractor/Accounting_Chapter_Summaries.pdf` |
| Anthropic Messages API | External system | HTTPS | Returns the JSON text of each reply | n/a |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Operator | CLI Entry Point | Starts the script with its options | Command line |
| CLI Entry Point | Chapter Summariser | Passes each selected chapter file | Python call |
| CLI Entry Point | Summary Cache | Reads the cached JSON when `--pdf-only` is set. A chapter with no cache file is skipped | JSON |
| CLI Entry Point | PDF Renderer | Passes the list of (chapter number, title, summary) | Python call |
| Chapter Summariser | Cleaned Chapters | Reads the chapter text | UTF-8 |
| Chapter Summariser | Token Chunker | Counts tokens and gets the chunks | Python call |
| Chapter Summariser | API Client | Sends one request per chunk, then one merge request for a long chapter | Python call |
| Chapter Summariser | Summary Cache | Reads a valid cache file, or writes a new one. An invalid cache file is ignored and regenerated | JSON |
| API Client | Anthropic Messages API | Sends the prompt with the system prompt | HTTPS, `anthropic` SDK |
| PDF Renderer | Summary PDF | Writes the PDF | `reportlab` |

## Behaviour notes

- The chunker splits only between blank lines. A single paragraph above 6000 tokens stays whole, so its chunk is larger than `MAX_CHUNK_TOKENS`.
- The merge request sends every partial summary in one prompt. The code does not limit its size.
- A reply that fails to parse is not retried. The exception stops the run, and no cache file is written for that chapter.

**Evidence:** `pdf_extractor/generate_summaries_pdf.py`
