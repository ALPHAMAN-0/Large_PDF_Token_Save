# PDF Extractor Pipeline: documentation

The PDF Extractor Pipeline is a set of Python scripts in the `pdf_extractor` folder. The operator runs them in order to turn one accounting textbook PDF into raw and cleaned chapter text, one JSON summary per chapter, and one summary PDF. The main technologies are Python 3, PyMuPDF, `tiktoken`, the Anthropic SDK and `reportlab`.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running the pipeline | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. They were written before this documentation and are not changed by it.

- [`README.md`](../README.md): the pipeline overview in the repository root.
- [`ARCHITECTURE.md`](../ARCHITECTURE.md): an earlier architecture note with a directory map.
- [`CLAUDE.md`](../CLAUDE.md): notes for AI coding agents.
- [`Instruction.md`](../Instruction.md): an earlier prompt file, kept as it is.
- [`pdf_extractor/prompth.md`](../pdf_extractor/prompth.md): the manual chapter-summary prompt for Claude Sonnet 4.6.
- [`pdf_extractor/chapters_summaries.md`](../pdf_extractor/chapters_summaries.md): a combined summary file that no script writes.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `01ccb1b` | Whole repository. The earlier docs layout was migrated to the five pillars |
