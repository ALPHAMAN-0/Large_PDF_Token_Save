# 10. Quality Requirements

This section lists the quality characteristics that the design serves, with one scenario for each. The requirement IDs point to the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    Quality["Quality"]
    Reliability["Reliability"]
    Efficiency["Performance efficiency"]
    Maintainability["Maintainability"]
    Accuracy["Functional suitability (accuracy)"]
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

The repository states no service levels or targets, and it has no measurements. The scenarios describe the behaviour the code provides, and each is checked by reading the code only.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Reliability | A run stops after 10 chapters. Running the Summary Script again sends only the chapters that have no valid cache file | Target not defined. Behaviour per `summarize_chapter` | [FR-08](../05-rtm/README.md#functional-requirements), [FR-13](../05-rtm/README.md#functional-requirements) |
| QS-02 | Reliability | An API call fails with a transient error. The call is tried again up to two more times before the run stops | Three attempts, waits of 1 s and 2 s, per `_call_api` | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Performance efficiency | A chapter of more than 6000 tokens is sent in chunks. Each chunk is at most 6000 tokens, unless one paragraph is longer than that | Target not defined. The paragraph case breaks the limit (see [§11](11-risks-and-technical-debt.md), R-14) | [NFR-01](../05-rtm/README.md#non-functional-requirements) (Partial) |
| QS-04 | Performance efficiency | Cleaning removes exercise blocks and noise. The token counts before and after cleaning are printed for each chapter | Printed by `optimize_chapters.py`. No target defined | [FR-05](../05-rtm/README.md#functional-requirements) |
| QS-05 | Maintainability | A person can read the output of each stage before the next stage runs | Stage outputs in `pdf_extractor/chapters` and `pdf_extractor/chapters_optimized` | [FR-03](../05-rtm/README.md#functional-requirements), [FR-04](../05-rtm/README.md#functional-requirements) |
| QS-06 | Functional suitability (accuracy) | The model marks facts it is unsure of with `[VERIFY]` | Not measured. The code does not check the marks, and the model may not add them | [NFR-04](../05-rtm/README.md#non-functional-requirements) (Unverified) |

## Gaps

- No test files exist, so none of the scenarios is checked by a test.
- The manual check of summaries against the source is described in `pdf_extractor/prompth.md`. The code does not run it ([NFR-05](../05-rtm/README.md#non-functional-requirements), Not implemented).
- QS-03 describes the intended limit. The code does not enforce it for a single long paragraph or for the merge request.

**Evidence:** `pdf_extractor/generate_summaries_pdf.py`, `pdf_extractor/optimize_chapters.py`, `pdf_extractor/prompth.md`
