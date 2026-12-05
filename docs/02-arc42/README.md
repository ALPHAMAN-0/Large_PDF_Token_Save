# arc42 Architecture Documentation

The PDF Extractor Pipeline is a set of Python scripts in the `pdf_extractor` folder. The operator runs them by hand, in order. They turn one accounting textbook PDF into raw chapter text, cleaned chapter text, one JSON summary per chapter, and one summary PDF. There is no server, no database and no deployment. The architecture is described in the twelve standard arc42 sections below. The diagrams live in the [C4 model](../03-c4-model/README.md), and the reasons for the main choices live in the [ADRs](../04-adr/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and Goals](01-introduction-and-goals.md) | What the pipeline produces, its four quality goals and its stakeholders |
| 2 | [Architecture Constraints](02-architecture-constraints.md) | Python only, no dependency file, macOS fonts, one API key, fixed chapter titles |
| 3 | [Context and Scope](03-context-and-scope.md) | The operator, the reader, the source PDF, the Anthropic API and the font files |
| 4 | [Solution Strategy](04-solution-strategy.md) | File-based stages, a JSON cache for paid calls, token-based chunking, reportlab |
| 5 | [Building Block View](05-building-block-view.md) | The four stage scripts, their input and output files, and the Summary Script's parts |
| 6 | [Runtime View](06-runtime-view.md) | Four runs: extract and split, clean, summarise and render, and render from the cache |
| 7 | [Deployment View](07-deployment-view.md) | Runs on one developer machine; no hosting, no build, no CI |
| 8 | [Crosscutting Concepts](08-crosscutting-concepts.md) | Constants as configuration, files as state, retries, the cache key, UTF-8 |
| 9 | [Architecture Decisions](09-architecture-decisions.md) | The four ADRs: the MADR format, file-based stages, the Claude API summaries, reportlab |
| 10 | [Quality Requirements](10-quality-requirements.md) | Quality tree and six scenarios, with the gaps the code leaves |
| 11 | [Risks and Technical Debt](11-risks-and-technical-debt.md) | Copyright of the tracked source, undeclared dependencies, fixed paths, and more |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these pages |

## Quick tour

For a ten-minute overview, read:

1. [§1 Introduction and Goals](01-introduction-and-goals.md) for what the pipeline does.
2. [§3 Context and Scope](03-context-and-scope.md) and [C4 Level 1](../03-c4-model/01-system-context.md) for what it touches.
3. [§4 Solution Strategy](04-solution-strategy.md) for why it is built as it is.
4. [§5 Building Block View](05-building-block-view.md) and [C4 Level 2](../03-c4-model/02-container.md) for the parts and the files between them.

The requirements and their status are in the [RTM](../05-rtm/README.md).
