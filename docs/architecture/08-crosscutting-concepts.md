# 8. Crosscutting Concepts

## Configuration

Settings are constants at the top of each script. The only external setting is the `ANTHROPIC_API_KEY` environment variable. The value is never written to a file in this repository.

Command-line options exist only in `pdf_extractor/generate_summaries_pdf.py`:

- `--chapters` takes `all`, one number or a comma-separated list.
- `--pdf-only` builds the PDF from the cache and makes no API calls.

## Persistence

All state is on disk as files:

- Text: `pdf_extractor/output.txt`, and the chapter folders.
- JSON: one file per chapter in `pdf_extractor/summaries`. The JSON is written with an indent of 2 spaces.
- PDF: `pdf_extractor/Accounting_Chapter_Summaries.pdf`.

The cache key is the chapter file stem only. The cache does not record the cleaned text it was built from. If a chapter is cleaned again, the old summary is still used until its JSON file is deleted.

No database is used.

## Validation

- Cleaning rules are regular expressions in `pdf_extractor/optimize_chapters.py`. Lines that match are dropped.
- The model reply must parse as JSON. `_parse_json` strips a code fence if one is present and then calls `json.loads`. The reply is not checked against the schema.
- The summary stage does not check that the summary matches the source text.

## Error handling

- `_call_api` in `pdf_extractor/generate_summaries_pdf.py` retries an API call up to three times, with a wait of 1 second and then 2 seconds. It re-raises on the third failure.
- A failed JSON parse is not retried. The exception stops the run, and no cache file is written for that chapter.
- If no chapter file matches the `--chapters` filter, the summary stage exits with a message. The other stages do not check that their input files exist.
- Chapter cache files that are not valid JSON are ignored and regenerated.

## Logging and output

The scripts print to standard output. They use `print` calls with progress lines, token counts and token savings. The `logging` module is not used. No log file is written.

## Authentication and secrets

- The Anthropic SDK reads the key from the environment. The code does not contain a key.
- A scan of the scripts and the small text files found no key, token or password. The scan was limited to the files that were read directly. See the report in [section 11](11-risks-and-technical-debt.md).

## Text encoding and language

- All text files are read and written as UTF-8.
- The PDF uses Arial and Courier New. Both are registered from the macOS font folder so that non-ASCII characters render.
- The summaries are written in English. The source text is English.

## Token counting

The `cl100k_base` encoding is used to count tokens. The count is an estimate for the chunk size. It is not the exact count that the Claude model uses (inferred).

## Testing

Not applicable: the repository has no test files. See [section 10](10-quality-requirements.md).

## Logging of model output

The model reply is not logged. The chapter name, the chunk number and the error text of a failed attempt are printed.
