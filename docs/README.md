# Documentation

This folder documents the repository. The code lives in `pdf_extractor`. The docs cover the design, the decisions and the requirements.

## Contents

| Folder or file | What it holds |
|----------------|---------------|
| [architecture](architecture/README.md) | Architecture documentation in the arc42 structure, one file per section |
| [adr](adr/README.md) | Architecture decision records, with an index and a template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement, its design, code and tests |

## Docs as code

These rules apply to every change to this repository.

- The docs live in the repository, next to the code. They are Markdown files with Mermaid diagrams. Mermaid renders on GitHub.
- A change to the code that changes its design is made in the same pull request as the docs that describe it.
- A new architectural decision gets a new ADR in [adr](adr/README.md). An accepted ADR is never rewritten. A decision that changes is superseded by a new ADR.
- Each new requirement gets a row in [the traceability matrix](requirements/traceability-matrix.md).
- Links between docs are relative. Paths in backticks must be real paths in the repository.

## Reading order

1. [Architecture index](architecture/README.md) for the overall design.
2. [ADR index](adr/README.md) for the reasons behind the main choices.
3. [Traceability matrix](requirements/traceability-matrix.md) for what each requirement maps to in the code.
