# 10. Quality Requirements

## Quality tree

```mermaid
flowchart TD
    Quality["Quality"]
    Reliability["Reliability"]
    Efficiency["Efficiency"]
    Maintainability["Maintainability"]
    Accuracy["Accuracy of summaries"]
    Rerun["Reruns skip finished work"]
    Retry["API calls retry on failure"]
    Size["Requests stay within a token budget"]
    Inspect["Each stage output can be read"]
    Verify["Uncertain facts are marked"]

    Quality --> Reliability
    Quality --> Efficiency
    Quality --> Maintainability
    Quality --> Accuracy
    Reliability --> Rerun
    Reliability --> Retry
    Efficiency --> Size
    Maintainability --> Inspect
    Accuracy --> Verify
```

## Quality scenarios

The repository states no service levels or targets. The scenarios below describe behaviour that the code provides. No measurements exist in the repository.

| ID | Quality | Scenario | Code | Measured |
|----|---------|----------|------|----------|
| QS-01 | Reliability | A run stops after 10 chapters. Running the summary stage again sends only the chapters that have no cache file. | `summarize_chapter` in `pdf_extractor/generate_summaries_pdf.py` | No |
| QS-02 | Reliability | An API call fails with a transient error. The call is tried again up to two more times before the run stops. | `_call_api` in `pdf_extractor/generate_summaries_pdf.py` | No |
| QS-03 | Efficiency | A chapter of more than 6000 tokens is sent in chunks. No single chunk request is larger than 6000 tokens of chapter text, plus the prompt. | `chunk_text` in `pdf_extractor/generate_summaries_pdf.py` | No |
| QS-04 | Efficiency | Cleaning removes exercise blocks and noise. The before and after token counts are printed for each chapter. | `optimize_chapter` in `pdf_extractor/optimize_chapters.py` | No |
| QS-05 | Maintainability | A person can read the output of each stage before the next stage runs. | Stage outputs in `pdf_extractor/chapters` and `pdf_extractor/chapters_optimized` | No |
| QS-06 | Accuracy | The model marks facts it is unsure of with `[VERIFY]`. | System prompt and schema in `pdf_extractor/generate_summaries_pdf.py` | No. The code does not check the marks, and the model may not add them. |

## Gaps

- No test files exist, so none of the scenarios above is checked by a test.
- The manual check of summaries against the source is described in `pdf_extractor/prompth.md`. The code does not run it.
