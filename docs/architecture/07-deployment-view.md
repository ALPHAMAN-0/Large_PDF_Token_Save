# 7. Deployment View

## Hosting

Not applicable: the repository is not deployed. Every script runs on a local machine.

## Build

Not applicable: there is no build step, no Dockerfile, no CI workflow and no packaging file.

## Run environment

- Operating system: macOS. The PDF step opens font files from `/System/Library/Fonts/Supplemental`. (inferred from the code)
- Python: 3.14 is the version shown by the bytecode file name. (inferred)
- Packages named in the imports: PyMuPDF (imported as `fitz`), `tiktoken`, `anthropic` and `reportlab`. There is no file that pins their versions.
- Network: the summary stage needs internet access for the Anthropic API. The tokenizer may also download its encoding file on first use. (inferred)

## Configuration

| Name | Kind | Used by | Purpose |
|------|------|---------|---------|
| `ANTHROPIC_API_KEY` | Environment variable | The `anthropic` SDK, called from `pdf_extractor/generate_summaries_pdf.py` | Authenticates API calls (inferred: the SDK's default variable name) |
| `MODEL` | Constant in code | `pdf_extractor/generate_summaries_pdf.py` | Model name, `claude-sonnet-4-6` |
| `MAX_CHUNK_TOKENS` | Constant in code | `pdf_extractor/generate_summaries_pdf.py` | Chunk size, 6000 tokens |
| `MAX_RETRIES` | Constant in code | `pdf_extractor/generate_summaries_pdf.py` | Attempts per API call, 3 |

No configuration file is used. The repository does not contain a dotenv file.

## Run order

Run from inside the `pdf_extractor` folder. The root `README.md` gives the same order.

```text
python3 extract.py                  # writes output.txt
python3 split_chapters.py           # writes the chapters folder
python3 optimize_chapters.py        # writes the chapters_optimized folder
python3 generate_summaries_pdf.py   # writes summaries and the PDF
python3 generate_summaries_pdf.py --pdf-only   # rebuilds the PDF from the cache
```

The inspection scripts `inspect_text.py`, `find_headings.py` and `find_chapters.py` are optional. They print information and write nothing.

## Files in the repository that a run needs or produces

- Needed input: the source PDF `pdf_extractor/Accounting.doc.pdf`.
- Produced by a run: `pdf_extractor/output.txt`, `pdf_extractor/chapters`, `pdf_extractor/chapters_optimized`, `pdf_extractor/summaries` and `pdf_extractor/Accounting_Chapter_Summaries.pdf`.
- Ignored by `.gitignore`: the two virtual environment folders under `pdf_extractor` (named venv and venv_new), Python cache files and the Node modules folder.
- Not ignored: the source PDF, `pdf_extractor/output.txt` and the generated folders are tracked in the repository. See [section 11](11-risks-and-technical-debt.md).
