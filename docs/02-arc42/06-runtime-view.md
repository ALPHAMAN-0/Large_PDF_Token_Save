# 6. Runtime View

The pipeline has no server. Each scenario is one run of a script that the operator starts from the `pdf_extractor` folder. The participants use the names of the [C4 Container view](../03-c4-model/02-container.md).

## Scenario 1: extract the text and split it into chapters

The Extract Script and then the Split Script run in order. Both use file names relative to the current folder.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Ex as Extract Script
    participant Src as Source PDF
    participant Txt as Raw Text File
    participant Sp as Split Script
    participant Ch as Raw Chapters

    Op->>Ex: run from pdf_extractor
    Ex->>Src: open Accounting.doc.pdf and read each page
    Ex->>Txt: write text with page markers
    Op->>Sp: run from pdf_extractor
    Sp->>Txt: read all lines
    Sp->>Sp: find CHAPTER lines after line 1000
    Sp->>Ch: write one file per chapter
```

## Scenario 2: clean the chapters

The Clean Script reads each raw chapter in sorted order, removes the noise, and counts tokens before and after.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Opt as Clean Script
    participant Raw as Raw Chapters
    participant Clean as Cleaned Chapters

    Op->>Opt: run from pdf_extractor
    loop each chapter file in sorted order
        Opt->>Raw: read chapter text
        Opt->>Opt: remove page markers, page numbers, exercise blocks, numeric rows and option lines
        Opt->>Opt: count tokens before and after
        Opt->>Clean: write cleaned text
    end
    Opt-->>Op: print a table of token counts
```

Exercise blocks start at a line such as `E2.3 (LO ...)` (the codes BE, CA, E and P are matched) and end at the next `LEARNING OBJECTIVE` line. A line that matches no rule is kept.

## Scenario 3: summarise chapters and render the PDF

The Summary Script makes the API calls, uses the cache, and writes the PDF. A chapter that is already cached is not sent to the API again.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant G as Summary Script
    participant Cache as Summary Cache
    participant API as Anthropic Messages API
    participant PDF as Summary PDF

    Op->>G: run with an optional chapter filter
    loop each selected chapter
        G->>Cache: check for a JSON file with the same stem
        alt valid cache file
            Cache-->>G: stored summary
        else missing or invalid cache file
            G->>G: count tokens, and chunk if above 6000
            G->>API: one request per chunk, then a merge request if chunked
            API-->>G: JSON text
            G->>G: parse JSON
            G->>Cache: write JSON file
        end
    end
    G->>PDF: build cover, contents and chapter sections
```

Each API call is tried up to three times, with a wait of 1 second and then 2 seconds between tries. The third failure stops the run. A reply that does not parse as JSON is not retried. The run stops, and no cache file is written for that chapter.

## Scenario 4: rebuild the PDF from the cache only

Running the Summary Script with `--pdf-only` makes no API calls. It reads the cached JSON files and builds the PDF. A chapter with no cache file is skipped with a message.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant G as Summary Script
    participant Cache as Summary Cache
    participant PDF as Summary PDF

    Op->>G: run with --pdf-only
    loop each cleaned chapter file
        G->>Cache: read JSON file
        alt file missing
            G-->>Op: print skip message
        end
    end
    G->>PDF: build the PDF in two passes
```

**Evidence:** `pdf_extractor/extract.py`, `pdf_extractor/split_chapters.py`, `pdf_extractor/optimize_chapters.py`, `pdf_extractor/generate_summaries_pdf.py`
