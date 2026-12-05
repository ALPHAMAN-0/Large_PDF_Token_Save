# 5. Building Block View

This section shows the parts of the pipeline and what each one is responsible for. The diagrams are in the C4 model: [Level 2: Container](../03-c4-model/02-container.md) for the whole pipeline and [Level 3: Component](../03-c4-model/03-component.md) for the Summary Script.

## Level 1: the pipeline and its files

The pipeline has four stage scripts. Three helper scripts read the same files to help a person tune the stages, and are not needed for a run. Each stage reads the files written by the stage before it.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Extract Script | Reads each page of the source PDF and writes one text file with page markers | `pdf_extractor/extract.py` |
| Split Script | Finds the `CHAPTER n` lines after line 1000 and writes one file per chapter | `pdf_extractor/split_chapters.py` |
| Clean Script | Removes page markers, page numbers, exercise blocks, numeric rows and option lines. Prints token counts before and after | `pdf_extractor/optimize_chapters.py` |
| Summary Script | Summarises each cleaned chapter with Claude, caches the result, and renders the summary PDF | `pdf_extractor/generate_summaries_pdf.py` |
| Inspection Scripts | Print the ALL CAPS lines, the `CHAPTER n` lines and the first 100 lines. Used to tune the split. Not needed for a run | `pdf_extractor/inspect_text.py`, `pdf_extractor/find_headings.py`, `pdf_extractor/find_chapters.py` |
| Source PDF | The textbook, about 37 MB | `pdf_extractor/Accounting.doc.pdf` |
| Raw Text File | All pages, with markers | `pdf_extractor/output.txt` |
| Raw Chapters | Output of the Split Script | `pdf_extractor/chapters` |
| Cleaned Chapters | Output of the Clean Script, and the input of the Summary Script | `pdf_extractor/chapters_optimized` |
| Summary Cache | One JSON file per chapter | `pdf_extractor/summaries` |
| Summary PDF | Output of the Summary Script | `pdf_extractor/Accounting_Chapter_Summaries.pdf` |
| Prompt notes | Manual prompt text. No script runs it | `pdf_extractor/prompth.md` |
| Combined summary notes | A Markdown list of the summaries. No script writes it | `pdf_extractor/chapters_summaries.md` |
| Root notes | Project notes. Not run | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md` |

The Summary Script reads only the cleaned chapters. It does not read the raw chapters. No pipeline script imports another pipeline script.

## Level 2: inside the Summary Script

The Summary Script is the largest part of the code, at about 500 lines. Its parts are:

| Part | Responsibility | Source path |
|------|----------------|-------------|
| Settings | The model name, the chunk size, the retry count, the system prompt and the JSON schema text | `pdf_extractor/generate_summaries_pdf.py` |
| Token Chunker (`count_tokens`, `chunk_text`) | Counts tokens and splits long chapters at blank lines | `pdf_extractor/generate_summaries_pdf.py` |
| API Client (`_call_api`, `_parse_json`) | Calls the Messages API with up to three attempts, and parses the JSON reply | `pdf_extractor/generate_summaries_pdf.py` |
| Chapter Summariser (`summarize_chapter`) | Checks the cache, sends one request or a chunked set, and writes the cache | `pdf_extractor/generate_summaries_pdf.py` |
| PDF Renderer (`build_pdf` and helpers) | Styles, cover, contents, footer and chapter sections | `pdf_extractor/generate_summaries_pdf.py` |
| CLI Entry Point (`main`, `_parse_args`, `_chapter_files`) | The `--chapters` filter and the `--pdf-only` switch | `pdf_extractor/generate_summaries_pdf.py` |

## Important interfaces

- **Files between stages.** The stages share no code. They share the file names and folder names listed above. A chapter keeps the same stem in `chapters`, `chapters_optimized` and `summaries`.
- **Anthropic Messages API.** Called only from the API Client. The request carries the system prompt, the user prompt with the chapter text, and `max_tokens=2000`.

**Evidence:** `pdf_extractor/extract.py`, `pdf_extractor/split_chapters.py`, `pdf_extractor/optimize_chapters.py`, `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/inspect_text.py`, `pdf_extractor/find_headings.py`, `pdf_extractor/find_chapters.py`
