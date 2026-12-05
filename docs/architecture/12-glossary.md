# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| Chapter | One of the 24 chapters of the source textbook |
| Chunk | A group of consecutive paragraphs of at most 6000 tokens, used when a chapter is too long for one request |
| Cleaned chapter | A chapter file after the cleaning rules have run. Stored in `pdf_extractor/chapters_optimized` |
| Cache | The JSON files in `pdf_extractor/summaries`. A chapter with a cache file is not summarised again |
| Exercise block | A block of exercises or problems in the textbook. It starts with a code such as E2.3 followed by an LO reference. The cleaning rules remove it |
| Learning objective (LO) | A textbook marker that starts a new learning section. The cleaning rules use it to end a removed exercise block |
| `cl100k_base` | The tokenizer encoding from `tiktoken` used to count tokens |
| Token | A unit of text counted by the tokenizer. Used to size the chunks |
| Synthesis | The final request that merges the chunk summaries of one chapter into one summary |
| `[VERIFY]` | A marker the model adds to a fact it is unsure of. The prompt asks for it |
| Stem | The file name without the `.txt` or `.json` extension. The cache key |
| Summary PDF | The file `pdf_extractor/Accounting_Chapter_Summaries.pdf`, built by `reportlab` |
| `--pdf-only` | A command-line option that builds the PDF from the cache without API calls |
| `reportlab` | The Python library used to build the summary PDF |
| `PyMuPDF` | The Python library, imported as `fitz`, used to read the source PDF |
| ADR | Architecture decision record. See [../adr/README.md](../adr/README.md) |
| arc42 | The template used for this architecture documentation. See the [architecture index](README.md) |
