# C4 Deployment: how the pipeline runs

The repository has no deployment files: no Dockerfile, no CI workflow, no hosting configuration. The pipeline runs by hand on one developer machine, and it calls the Anthropic API over the network. Production hosting is unknown and is not drawn. This diagram shows the one run environment that the code supports.

```mermaid
flowchart TB
    op(["<b>Operator</b><br/>[Person]"])
    subgraph dev ["Developer machine [Deployment node: macOS, Python 3.14 (inferred)]"]
        scripts["<b>Pipeline Scripts</b><br/>[Container: Python 3 scripts]<br/>Run by hand from the pdf_extractor folder, one after another"]
        files[("<b>Pipeline Files</b><br/>[Container: local folder pdf_extractor]<br/>Source PDF, text, chapters, summary cache and PDF")]
    end
    subgraph cloud ["Anthropic cloud [Deployment node: hosted API]"]
        api["<b>Anthropic Messages API</b><br/>[External System]<br/>Returns JSON summaries"]
    end

    op -->|"Runs the scripts in a terminal"| scripts
    scripts -->|"Reads and writes files"| files
    scripts -->|"Sends requests using the ANTHROPIC_API_KEY variable<br/>[HTTPS]"| api

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class op c4person
    class scripts,files c4container
    class api c4external
    style dev fill:none,stroke:#444444
    style cloud fill:none,stroke:#444444
```

## Environments

| Environment | Where | How it is reached |
|-------------|-------|-------------------|
| Local | The developer machine | Run in a terminal from `pdf_extractor` |
| Production | Unknown: the repository has no deployment target | Not applicable |

## Environment variables

| Name | Purpose | Required |
|------|---------|----------|
| `ANTHROPIC_API_KEY` | Read by the `anthropic` SDK to authenticate the summary stage (inferred: this is the SDK's default name) | Yes, for the summary stage only. Not needed with `--pdf-only` |

The variable name is listed here. Its value is never written to a file in the repository.

## Run order

Run each command from inside the `pdf_extractor` folder. The root `README.md` gives the same order.

```text
python3 extract.py                              # writes output.txt
python3 split_chapters.py                       # writes chapters/
python3 optimize_chapters.py                    # writes chapters_optimized/
python3 generate_summaries_pdf.py               # writes summaries/ and the PDF
python3 generate_summaries_pdf.py --pdf-only    # rebuilds the PDF from the cache
```

**Evidence:** `README.md`, `pdf_extractor/generate_summaries_pdf.py`, `.gitignore`. No file in the repository is a deployment manifest.
