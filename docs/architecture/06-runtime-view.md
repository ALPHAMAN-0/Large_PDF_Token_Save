# 6. Runtime View

The repository has no server. Each scenario is one run of a script started by the operator.

## Scenario 1: extract the text and split it into chapters

`pdf_extractor/extract.py` and `pdf_extractor/split_chapters.py` run in order. Both use file names relative to the current folder, so they must run from `pdf_extractor`.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Ex as extract.py
    participant Src as Source PDF
    participant Txt as output.txt
    participant Sp as split_chapters.py
    participant Ch as chapters folder

    Op->>Ex: run from pdf_extractor
    Ex->>Src: open file and read each page
    Ex->>Txt: write text with page markers
    Op->>Sp: run from pdf_extractor
    Sp->>Txt: read all lines
    Sp->>Sp: find CHAPTER lines after line 1000
    Sp->>Ch: write one file per chapter
```

## Scenario 2: clean the chapters

`pdf_extractor/optimize_chapters.py` reads each raw chapter, removes noise, and counts tokens before and after.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Opt as optimize_chapters.py
    participant Raw as chapters folder
    participant Clean as chapters_optimized folder

    Op->>Opt: run from pdf_extractor
    loop each chapter file in sorted order
        Opt->>Raw: read chapter text
        Opt->>Opt: remove page markers numbers exercises and option lines
        Opt->>Opt: count tokens before and after
        Opt->>Clean: write cleaned text
    end
    Opt-->>Op: print a table of token counts
```

## Scenario 3: summarise chapters and render the PDF

`pdf_extractor/generate_summaries_pdf.py` makes the API calls, uses the cache, and writes the PDF. A chapter that is already cached is not sent to the API again.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant G as generate_summaries_pdf.py
    participant Cache as summaries folder
    participant API as Claude API
    participant PDF as Summary PDF

    Op->>G: run with optional chapter filter
    loop each selected chapter
        G->>Cache: check for a JSON file with the same stem
        alt cache hit
            Cache-->>G: stored summary
        else cache miss
            G->>G: count tokens and chunk if above 6000
            G->>API: one request per chunk, then a merge request if chunked
            API-->>G: JSON text
            G->>G: parse JSON
            G->>Cache: write JSON file
        end
    end
    G->>PDF: build cover contents and chapter sections
```

Each API call is tried up to three times with a wait of 1 second and then 2 seconds between tries. The third failure stops the run.

## Scenario 4: rebuild the PDF from the cache only

Running `pdf_extractor/generate_summaries_pdf.py` with `--pdf-only` makes no API calls. It reads the cached JSON files and builds the PDF. A chapter with no cache file is skipped with a message.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant G as generate_summaries_pdf.py
    participant Cache as summaries folder
    participant PDF as Summary PDF

    Op->>G: run with pdf-only option
    loop each cleaned chapter file
        G->>Cache: read JSON file
        alt file missing
            G-->>Op: print skip message
        end
    end
    G->>PDF: build the PDF in two passes
```
