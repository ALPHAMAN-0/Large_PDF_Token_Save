# 7. Deployment View

This section describes where the pipeline runs and how it is configured. The deployment diagram is [C4 Deployment](../03-c4-model/05-deployment.md).

## Hosting

Not applicable: the repository is not deployed. Every script runs on a local machine that the operator controls. No production target exists in the repository.

## Build

Not applicable: there is no build step, no Dockerfile, no CI workflow and no packaging file. The `.github/workflows` folder does not exist in the repository.

## Run environment

- **Operating system:** macOS. The PDF step opens font files from `/System/Library/Fonts/Supplemental` (inferred from the code).
- **Python:** 3.14 is the version shown by the bytecode file name (inferred).
- **Packages named in the imports:** PyMuPDF (imported as `fitz`), `tiktoken`, `anthropic` and `reportlab`. No file pins their versions.
- **Network:** the summary stage needs internet access for the Anthropic API. The tokenizer may download its encoding on first use (inferred).

## Configuration

| Name | Kind | Used by | Purpose | Required |
|------|------|---------|---------|----------|
| `ANTHROPIC_API_KEY` | Environment variable | The `anthropic` SDK, called from the Summary Script | Authenticates API calls (inferred: the SDK's default name) | Yes, for the summary stage. Not needed with `--pdf-only` |
| `MODEL` | Constant in code | Summary Script | Model name, `claude-sonnet-4-6` | Fixed in code |
| `MAX_CHUNK_TOKENS` | Constant in code | Summary Script | Chunk size, 6000 tokens | Fixed in code |
| `MAX_RETRIES` | Constant in code | Summary Script | Attempts per API call, 3 | Fixed in code |

No configuration file is used. The repository contains no dotenv file. The variable name is listed here; its value is never written to a file in the repository.

## Run order

Run from inside the `pdf_extractor` folder. The root `README.md` gives the same order.

```text
python3 extract.py                              # writes output.txt
python3 split_chapters.py                       # writes the chapters folder
python3 optimize_chapters.py                    # writes the chapters_optimized folder
python3 generate_summaries_pdf.py               # writes summaries and the PDF
python3 generate_summaries_pdf.py --pdf-only    # rebuilds the PDF from the cache
```

The inspection scripts `inspect_text.py`, `find_headings.py` and `find_chapters.py` are optional. They print information and write nothing.

## Files in the repository that a run needs or produces

- **Needed input:** the source PDF `pdf_extractor/Accounting.doc.pdf`.
- **Produced by a run:** `pdf_extractor/output.txt`, `pdf_extractor/chapters`, `pdf_extractor/chapters_optimized`, `pdf_extractor/summaries` and `pdf_extractor/Accounting_Chapter_Summaries.pdf`.
- **Ignored by `.gitignore`:** the two virtual environment folders under `pdf_extractor` (`venv` and `venv_new`), Python cache files and `node_modules`.
- **Not ignored:** the source PDF, `pdf_extractor/output.txt` and the generated folders are tracked in the repository. Python cache files are also tracked, although `.gitignore` lists them. See [§11](11-risks-and-technical-debt.md).

**Evidence:** `README.md`, `.gitignore`, `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/extract.py`
