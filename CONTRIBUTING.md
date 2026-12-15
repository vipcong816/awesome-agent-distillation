# Contributing to Awesome Agent Distillation

Thank you for your interest in contributing! This list aims to be a high-quality, curated collection of papers and resources on **Agent Distillation**.

## What belongs here

> 📌 **Date scope**: only works **first released in 2026 or later** (by first public preprint / publication date).

A paper or resource is in scope if it concerns **persistent transfer of task-solving knowledge from a teacher agent to a student agent**, where the knowledge is retained in at least one of the three substrates:

1. **Model (Parametric)** — trajectory SFT / agent tuning, on-policy distillation, RL with teacher feedback;
2. **Artifact** — distilled memory, experience, skills, tools / MCP boxes, guidelines;
3. **Harness** — distilled workflows, agent graphs, controllers, routing & recovery logic.

2026+ agentic benchmarks used to evaluate distilled students are also welcome.

> Inference-time prompting tricks, multi-agent collaboration, and feedback that leaves **no persistent change** in the student are generally *out of scope*.

## How to contribute

- **Open an issue** to suggest a paper, report a dead link, or discuss the taxonomy.
- **Open a pull request** to add or fix entries directly.

## Entry format

Entries live in Markdown tables, ordered **newest first** within each section:

```markdown
| [**Paper Title**](https://arxiv.org/abs/XXXX.XXXXX) | Venue | YYYY-MM | [Github](https://github.com/org/repo) | [Data](https://link-to-data) |
```

- Link the title to the arXiv **abstract page** (or ACL Anthology / proceedings page when no arXiv version exists).
- `Venue` = `NeurIPS`, `ICLR`, `Findings of ACL`, … use `arXiv` when not (yet) published.
- `Date` = first public release date (`YYYY-MM`).
- `Code` / `Data` columns: official open-source links only; leave empty when unavailable.
- One line per entry; keep the five-column structure (`Title | Venue | Date | Code | Data`).

## Quality bar

- Verify that links work before submitting.
- Do not add your own work unless it is publicly available (paper + abstract page).
- Keep descriptions neutral and factual.

By contributing, you agree that your contributions are released under the [CC0 1.0 Universal](LICENSE) dedication.
