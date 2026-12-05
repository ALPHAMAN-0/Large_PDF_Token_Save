# 11. Risks and Technical Debt

Each risk was seen in the code or in the repository files. The mitigation is a suggestion. No change has been made.

| ID | Risk | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| R-01 | Copyrighted textbook content is tracked in a public repository. The source PDF is about 37 MB. The extracted text, the chapter files and the summaries are also tracked. | `pdf_extractor/Accounting.doc.pdf`, `pdf_extractor/output.txt`, `pdf_extractor/chapters`, `.gitignore` does not exclude them | Confirm the right to publish the source. If not, move the source and derived files out of the repository. Add them to `.gitignore`. Do this before the repository stays public. |
| R-02 | Dependencies are not declared. A fresh setup may install versions that do not work together. | No `requirements.txt` or `pyproject.toml` in the repository | Add a dependency file that pins the four libraries named in the imports. |
| R-03 | Three stage scripts use file names relative to the current folder. Running them from the wrong folder writes files in the wrong place or fails. | `pdf_extractor/extract.py`, `pdf_extractor/split_chapters.py`, `pdf_extractor/optimize_chapters.py` | Build paths from the script folder, as `pdf_extractor/generate_summaries_pdf.py` already does with `SCRIPT_DIR`. |
| R-04 | Font paths are fixed to macOS. The PDF stage fails on other systems. | `_SUPP` in `pdf_extractor/generate_summaries_pdf.py` | Bundle the fonts, or fall back to a built-in font with a check. |
| R-05 | A reply cut off at 2000 tokens fails to parse. The run then stops with no cache file for that chapter. | `max_tokens=2000` in `_call_api`, and `_parse_json` in `pdf_extractor/generate_summaries_pdf.py` | Catch the parse error, retry once, and name the chapter in the message. Raise the limit if long chapters need it. |
| R-06 | Summaries are written by a model and are not checked against the source. Wrong facts can reach the PDF. | Prompt rules in `pdf_extractor/generate_summaries_pdf.py`, manual checklist in `pdf_extractor/prompth.md` | Run the checklist in `pdf_extractor/prompth.md` on each chapter. Spot-check the numbers. |
| R-07 | The cleaning rules can remove real text. The rules drop any line made only of digits, spaces and money or punctuation symbols. They also drop any line that is only one to four digits, and every line from an exercise code until the next learning objective. | `optimize_chapter` in `pdf_extractor/optimize_chapters.py` | Compare a sample of raw and cleaned chapters by hand. Add tests for the rules. |
| R-08 | Chapter detection depends on a fixed line number and on a fixed list of titles. A different book needs code changes. | Line 1000 cut-off in `pdf_extractor/split_chapters.py`, `chapter_titles` in the same file and `CHAPTER_TITLES` in `pdf_extractor/generate_summaries_pdf.py` | Move the title list and the start line into a config file or make them arguments. |
| R-09 | The summary cache is keyed by file name only. Changed chapter text does not invalidate the cache. | `summarize_chapter` in `pdf_extractor/generate_summaries_pdf.py` | Store a hash of the cleaned text in each cache file, and regenerate when it changes. |
| R-10 | `pdf_extractor/chapters_summaries.md` is described as generated output, but no script writes it. | `pdf_extractor/chapters_summaries.md`, `README.md` | Add a script that writes the file, or remove the file and the description. |
| R-11 | Cost is not tracked or capped. Each run can make many paid calls. | No usage or budget code in `pdf_extractor/generate_summaries_pdf.py` | Print the token usage from each reply and add a maximum number of calls per run. |
| R-12 | No test files exist. Changes to the cleaning and chunking rules are not checked. | No test files in the repository | Add tests for `optimize_chapter`, `chunk_text` and `_parse_json` in `pdf_extractor`. |
| R-13 | Root notes use wiki-style links, which do not render as links on GitHub. `Instruction.md` reads as an agent prompt and not as project documentation. | `ARCHITECTURE.md`, `CLAUDE.md`, the single-word notes at the root, `Instruction.md` | Keep the notes or move them under `docs`. This documentation set does not change them. |

## Technical debt summary

The largest debt is the mix of hard-coded paths, missing dependency versions and no tests. Each stage works on its own, but none checks its input. See [ADR-0002](../adr/0002-file-based-pipeline-stages.md).
