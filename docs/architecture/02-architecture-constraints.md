# 2. Architecture Constraints

## Technical constraints

| Constraint | Source | Effect |
|------------|--------|--------|
| Python is the only language | All `.py` files in `pdf_extractor` | No other runtime is needed by the code |
| No dependency manifest | No `requirements.txt`, `pyproject.toml` or lock file in the repository | Library versions are not pinned |
| Libraries imported: `fitz` (PyMuPDF), `tiktoken`, `anthropic`, `reportlab` | Import lines in `pdf_extractor/extract.py`, `pdf_extractor/optimize_chapters.py` and `pdf_extractor/generate_summaries_pdf.py` | These are the packages a setup must install (inferred from imports) |
| Python 3.14 | Bytecode file `pdf_extractor/__pycache__/generate_summaries_pdf.cpython-314.pyc` | The scripts were last run with Python 3.14 (inferred from the file name) |
| Model is `claude-sonnet-4-6` | `MODEL` in `pdf_extractor/generate_summaries_pdf.py` | Changing the model means editing the code |
| API key comes from the environment | `anthropic.Anthropic()` with no key argument in `pdf_extractor/generate_summaries_pdf.py` | The key is read from the environment by the SDK (inferred: the SDK's default variable is `ANTHROPIC_API_KEY`) |
| macOS font files are required | `_SUPP` path in `pdf_extractor/generate_summaries_pdf.py` | The PDF step fails on systems without these fonts |
| Source PDF is a local file | The PDF is opened by its file name, Accounting.doc.pdf, in `pdf_extractor/extract.py` | The source file must sit in `pdf_extractor` |
| Relative file paths | `pdf_extractor/extract.py`, `pdf_extractor/split_chapters.py`, `pdf_extractor/optimize_chapters.py` | These scripts must run from inside `pdf_extractor` |
| Fixed chapter titles | `chapter_titles` in `pdf_extractor/split_chapters.py` and `CHAPTER_TITLES` in `pdf_extractor/generate_summaries_pdf.py` | A different book needs code changes |

## Organisational constraints

Not applicable: the repository states no team, process or release constraints.

## Conventions

- Chapter files are named chapter, then a two-digit number, then the first 30 characters of the title with spaces replaced by underscores. Example: `pdf_extractor/chapters/chapter_01_Financial_Reporting_and_Accoun.txt`.
- The same chapter stem is used in `pdf_extractor/chapters`, `pdf_extractor/chapters_optimized` and `pdf_extractor/summaries`.
- Pipeline code lives flat in `pdf_extractor`. There is no src folder.
- Output is written to files. Nothing is written to a database.
- Errors are not caught in most places. A failure stops the script.
