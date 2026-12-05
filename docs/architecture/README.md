# Architecture (arc42)

This folder holds the architecture documentation for the repository, in the arc42 structure from [arc42.org](https://arc42.org). Each section is one file.

The repository is a set of Python scripts in `pdf_extractor`. They turn an accounting textbook PDF into chapter text, cleaned chapter text, Claude-written chapter summaries and a summary PDF. The stages run in order, and each stage reads the files that the previous stage wrote.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

The decision records are in [../adr](../adr/README.md). The requirements matrix is in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
