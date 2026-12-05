# 8. Crosscutting Concepts

This section covers the concepts that more than one script uses: configuration, state, validation, errors, logging, secrets, encoding and token counting.

## Configuration

Settings are constants at the top of each script. The only external setting is the `ANTHROPIC_API_KEY` environment variable, which the SDK reads. Its value is never written to a file in this repository.

Command-line options exist only in the Summary Script (`pdf_extractor/generate_summaries_pdf.py`):

- `--chapters` takes `all`, one number, or a comma-separated list such as `1,3,5`.
- `--pdf-only` builds the PDF from the cache and makes no API calls.

## Persistence

All state is on disk as files. No database is used.

- Text: `pdf_extractor/output.txt`, and the chapter folders.
- JSON: one file per chapter in `pdf_extractor/summaries`, written with an indent of 2 spaces.
- PDF: `pdf_extractor/Accounting_Chapter_Summaries.pdf`.

The cache key is the chapter file stem only. The cache does not record the cleaned text it was built from. If a chapter is cleaned again, the old summary is still used until its JSON file is deleted (risk R-09 in [§11](11-risks-and-technical-debt.md)).

## Validation

- Cleaning rules are regular expressions in `pdf_extractor/optimize_chapters.py`. A line that matches a rule is dropped. Lines are never checked against the source text.
- The model reply must parse as JSON. `_parse_json` removes a code fence if one is present and then calls `json.loads`. The reply is not checked against the schema.
- The Summary Script does not check that a summary matches the source text (NFR-05).
- No stage checks that its input files exist, except that the Summary Script exits when no chapter file matches `--chapters`.

## Error handling

- `_call_api` in `pdf_extractor/generate_summaries_pdf.py` retries an API call up to three times, with a wait of 1 second and then 2 seconds. It re-raises the error on the third failure.
- A reply that fails to parse as JSON is not retried. The exception stops the run, and no cache file is written for that chapter.
- A cache file that is not valid JSON is ignored, and the chapter is summarised again.
- If no chapter file matches the `--chapters` filter, the Summary Script exits with a message.
- Most other errors are not caught. A failure stops the script.

## Logging and output

The scripts print to standard output with `print` calls. The output shows progress lines, token counts, chunk counts and retry messages. The `logging` module is not used, and no log file is written.

## Authentication and secrets

- The Anthropic SDK reads the key from the environment. The code does not contain a key (NFR-06).
- A scan of the tracked text files found no key, token, private key or connection string.
- Some files contain text that looks like an email address. These are textbook text and not project contact details. See [§11](11-risks-and-technical-debt.md).

## Text encoding and language

- All text files are read and written as UTF-8.
- The summary PDF uses Arial and Courier New. Both are registered from the macOS font folder, so non-ASCII characters render.
- The summaries are written in English, and the source text is English.

## Token counting

The `cl100k_base` encoding from `tiktoken` counts tokens. The count is used to size the chunks. It is an estimate: the count that the Claude model uses may differ (inferred).

## Model output

The model reply is not logged. The chapter name, the chunk number and the error text of a failed attempt are printed.

## Testing

Not applicable: the repository has no test files. The requirements that lack a test are listed in the [RTM](../05-rtm/README.md) and in [§10](10-quality-requirements.md).
