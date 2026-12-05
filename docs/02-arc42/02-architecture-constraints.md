# 2. Architecture Constraints

This section lists the limits that the technology, the organisation and the team's conventions place on the design.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python is the only language | All `.py` files in `pdf_extractor` |
| Python 3.14 is the last known runtime | The bytecode file `pdf_extractor/__pycache__/generate_summaries_pdf.cpython-314.pyc` (inferred from the file name) |
| Four third-party libraries are imported: `fitz` (PyMuPDF), `tiktoken`, `anthropic` and `reportlab` | Import lines in `pdf_extractor/extract.py`, `pdf_extractor/optimize_chapters.py` and `pdf_extractor/generate_summaries_pdf.py`. These are the packages a setup must install (inferred from the imports) |
| No dependency manifest exists | No `requirements.txt`, `pyproject.toml`, `package.json` or lock file in the repository. Library versions are not pinned |
| The model is `claude-sonnet-4-6` | `MODEL` in `pdf_extractor/generate_summaries_pdf.py`. Changing the model means editing the code |
| The API key comes from the environment | `anthropic.Anthropic()` is called with no key argument. The SDK reads the key from the environment (inferred: the default variable is `ANTHROPIC_API_KEY`) |
| macOS font files are required | `_SUPP` in `pdf_extractor/generate_summaries_pdf.py` points to `/System/Library/Fonts/Supplemental`. The PDF stage fails on systems without these fonts |
| The source PDF is a local file with a fixed name | `pdf_extractor/extract.py` opens `Accounting.doc.pdf`. The file must sit in `pdf_extractor` |
| Relative file paths | `pdf_extractor/extract.py`, `pdf_extractor/split_chapters.py` and `pdf_extractor/optimize_chapters.py` use names relative to the current folder. They must run from `pdf_extractor` |
| Fixed chapter titles | `chapter_titles` in `pdf_extractor/split_chapters.py` and `CHAPTER_TITLES` in `pdf_extractor/generate_summaries_pdf.py`. A different book needs code changes |

## Organisational constraints

Not applicable: the repository states no team, process or release constraints.

## Conventions

- Chapter files are named `chapter`, then a two-digit number, then the first 30 characters of the title with spaces replaced by underscores. Example: `pdf_extractor/chapters/chapter_01_Financial_Reporting_and_Accoun.txt`.
- The same chapter stem is used in `pdf_extractor/chapters`, `pdf_extractor/chapters_optimized` and `pdf_extractor/summaries`.
- Pipeline code lives flat in `pdf_extractor`. There is no `src` folder.
- Output is written to files. Nothing is written to a database.
- Most places do not catch errors. A failure stops the script (see [§8](08-crosscutting-concepts.md)).
- Architecture decisions are recorded in MADR format in [`docs/04-adr`](../04-adr/README.md).

**Evidence:** `pdf_extractor/*.py`, `.gitignore`, `pdf_extractor/__pycache__`, `ARCHITECTURE.md`
