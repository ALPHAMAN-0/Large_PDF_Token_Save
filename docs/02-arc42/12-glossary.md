# 12. Glossary

Terms in alphabetical order, as used in the code and in these docs.

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture decision record. See [`docs/04-adr`](../04-adr/README.md) |
| arc42 | The 12-section template for architecture documentation. See the [arc42 index](README.md) |
| Cache | The JSON files in `pdf_extractor/summaries`. A chapter with a valid cache file is not summarised again |
| Chapter | One of the 24 chapters of the source textbook |
| Chunk | A group of consecutive paragraphs, sized to at most 6000 tokens where possible, used when a chapter is too long for one request |
| Cleaned chapter | A chapter file after the cleaning rules have run. Stored in `pdf_extractor/chapters_optimized` |
| `cl100k_base` | The tokenizer encoding from `tiktoken` that counts tokens |
| C4 model | The four-level model (context, container, component, code) used for the diagrams. See the [C4 index](../03-c4-model/README.md) |
| Exercise block | A block of exercises or problems in the textbook. It starts with a code such as `E2.3 (LO ...)`. The cleaning rules remove it |
| `--pdf-only` | The command-line option that builds the PDF from the cache, without API calls |
| Learning objective (LO) | A textbook marker that starts a new learning section. The cleaning rules use it to end a removed exercise block |
| `MAX_CHUNK_TOKENS` | The constant that sets the chunk size, 6000 tokens |
| MADR | Markdown Architectural Decision Records, the ADR format used here, version 4.0 |
| PyMuPDF | The Python library, imported as `fitz`, that reads the source PDF |
| `reportlab` | The Python library that builds the summary PDF |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md) |
| Stem | The file name without the `.txt` or `.json` extension. The cache key |
| Summary PDF | The file `pdf_extractor/Accounting_Chapter_Summaries.pdf`, built by `reportlab` |
| Synthesis | The final request that merges the chunk summaries of one chapter into one summary. Also called the merge request |
| Token | A unit of text counted by the tokenizer. Used to size the chunks |
| `[VERIFY]` | A marker that the model adds to a fact it is unsure of. The system prompt asks for it |
