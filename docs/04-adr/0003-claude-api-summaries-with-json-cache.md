---
status: accepted
date: 2026-06-01
decision-makers: project maintainers
---

# Summarise chapters with the Claude API into a JSON schema, with an on-disk cache

## Context and Problem Statement

A cleaned chapter can be too long for one comfortable model request. The summary script counts tokens with the `cl100k_base` encoding and splits a chapter above 6000 tokens (`MAX_CHUNK_TOKENS` in `pdf_extractor/generate_summaries_pdf.py`). The PDF renderer reads named keys such as `keyTopics` and `importantDefinitions`, so every summary needs the same fields. Each API call costs money and can fail. How should chapters be summarised so that the output has a fixed shape and reruns do not pay twice?

## Decision Drivers

* The PDF renderer needs the same keys for every chapter.
* Each API call costs money, and reruns must not repeat finished work.
* Each request must stay within a fixed token budget.

## Considered Options

* Send each chapter to the Claude API in a JSON schema, split long chapters, and cache each result as JSON (chosen)
* Send each whole chapter in one call
* Write the summaries by hand
* Use a local model or top-K retrieval

## Decision Outcome

Chosen option: "Send each chapter to the Claude API in a JSON schema, split long chapters, and cache each result as JSON", because it gives every chapter the same structure, keeps each request within 6000 tokens of chapter text, and makes a rerun free for the chapters that are already cached.

We call the Anthropic Messages API with the model `claude-sonnet-4-6`, `temperature=0` and a JSON schema in the prompt. A chapter above 6000 tokens is split into paragraph chunks. Each chunk is summarised, and a final call merges the partial summaries. The result for each chapter is cached as a JSON file in `pdf_extractor/summaries`, named after the chapter file stem. A cached chapter is not sent again.

### Consequences

* Good, because the output has the same shape for every chapter.
* Good, because reruns cost nothing for chapters that are already cached.
* Good, because paragraph-based chunks keep each request within a fixed budget.
* Bad, because the step needs the `ANTHROPIC_API_KEY` environment variable and network access.
* Bad, because the summary quality depends on the model. The model output is not checked against the source text. The prompt asks the model to mark uncertain facts with `[VERIFY]`, but the code does not check that it did.
* Bad, because `max_tokens` is 2000 for each call. A long reply can be cut off, and the JSON parse then stops the run.
* Bad, because a single paragraph above 6000 tokens is not split, so its chunk can be larger than the limit (see the code of `chunk_text`).
* Bad, because the cache is keyed by file name only. A changed chapter does not invalidate its old summary.

### Confirmation

`pdf_extractor/generate_summaries_pdf.py` holds the `MODEL` and `MAX_CHUNK_TOKENS` constants. `anthropic.Anthropic()` is created with no key argument, so the key comes from the environment. `summarize_chapter` returns a cached result before any API call. A reviewer checks that a change to the model or the chunk size keeps these constants in one place.

## Pros and Cons of the Options

### Send each whole chapter in one call

* Good, because it is the simplest code, with no merge step.
* Bad, because a long chapter may not fit the model input, and it costs more per call (inferred).

### Write the summaries by hand

* Good, because a person checks every step.
* Bad, because it is slow for 24 chapters (inferred).

### A local model or top-K retrieval

* Good, because there is no API cost and no network dependency.
* Bad, because it needs a local model or an index. `pdf_extractor/prompth.md` names retrieval with citations as an option, but the code does not use it (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/summaries` (24 cache files), `pdf_extractor/prompth.md`, and the commit `d484b52` (2026-06-01) that added the summary script. The original reasoning was not recorded; points marked (inferred) are reconstructed.
