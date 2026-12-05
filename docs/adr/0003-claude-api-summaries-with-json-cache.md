# ADR-0003: Summarise chapters with the Claude API into a JSON schema, with an on-disk cache

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the 24 summary files in `pdf_extractor/summaries`.

## Context

Each cleaned chapter is large. The summary script counts tokens with the `cl100k_base` encoding and splits any chapter above 6000 tokens (`MAX_CHUNK_TOKENS` in `pdf_extractor/generate_summaries_pdf.py`). The summaries must have a fixed set of fields, because the PDF renderer reads named keys such as `keyTopics` and `importantDefinitions`. Each API call costs money and can fail. The file `pdf_extractor/prompth.md` holds the same prompt for manual use with the Claude Sonnet 4.6 model.

## Decision

We send each chapter to the Anthropic Messages API with the model `claude-sonnet-4-6`, `temperature=0` and a JSON schema in the prompt. A chapter above 6000 tokens is split into paragraph chunks. Each chunk is summarised, and a final call merges the partial summaries. The result for each chapter is cached as a JSON file in `pdf_extractor/summaries`, named after the chapter file stem. A cached chapter is not sent again.

## Alternatives Considered

### Alternative 1: Send each whole chapter in one call

- **Pros**: Simplest code. No merge step.
- **Cons**: A long chapter may not fit the model input and costs more per call.
- **Why not**: The code chunks anything above 6000 tokens, so the author chose to bound each call. (inferred)

### Alternative 2: Write summaries by hand

- **Pros**: Human judgement at every step.
- **Cons**: Slow for 24 chapters.
- **Why not**: The repository automates the step and stores structured output. (inferred)

### Alternative 3: Local model or top-K retrieval

- **Pros**: No API cost and no network dependency.
- **Cons**: Needs a local model or an index.
- **Why not**: `pdf_extractor/prompth.md` names retrieval with citations as an option. The code does not use it. (inferred)

## Consequences

### Positive

- The output has the same shape for every chapter.
- Rerunning the script costs nothing for chapters already cached.
- Token-sized chunks keep each request within a fixed budget.

### Negative

- The step needs the `ANTHROPIC_API_KEY` environment variable and network access.
- Summary quality depends on the model.

### Risks

- Model output is not checked against the source text. The prompt asks the model to mark uncertain facts with `[VERIFY]`. The code does not check that it did.
- `max_tokens` is 2000 for each call. A long answer can be cut off. The JSON parse then fails and the run stops. See [section 11](../architecture/11-risks-and-technical-debt.md).
