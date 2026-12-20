<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="640" alt="Rihhadatul Aimi — NLP &amp; Behavioral Finance AI">
  </picture>
</p>

<p align="center"><strong>Applied AI for finance, accounting and decision-making.</strong></p>

<p align="center">
  <a href="https://github.com/redsandr/fskill">fskill</a> ·
  <a href="https://rag-variance-explainer.vercel.app">RAG demo</a> ·
  <a href="https://github.com/redsandr/rihhadatul-aimi-portfolio">Portfolio</a> ·
  <a href="mailto:aimirihad@gmail.com">Email</a>
</p>

I’m Rihhadatul Aimi (Sebas), an independent researcher working at the intersection of finance, AI engineering and behavioral science. I build systems that connect financial questions to verifiable evidence, with an emphasis on accounting workflows, agent reliability and Indonesian investor behavior.

## Current focus — fskill

**[fskill](https://github.com/redsandr/fskill)** is an open-source finance skill for AI agents including Claude Code, Codex and ChatGPT. It helps finance teams investigate ledger discrepancies, reconcile reports, validate migrations and prepare financial close work.

- Deterministic Python checks connect reported figures to source files, sheets and rows.
- Evidence sheets and run logs support review, while correction previews are tested before an operator approves and applies them.
- Askboss gives users control over the scope and completion of multi-step finance tasks.
- Current engineering work focuses on large-file performance, agent evaluation, reliable evidence completion and token efficiency.

| Selected engineering results (v2.2.0) | Before | After |
| --- | ---: | ---: |
| Inventory, 2 × 5,000 rows | 4.7 s | 2.0 s |
| CSV search, 500,000 rows — peak memory | ~282 MiB | ~29 MiB |

Benchmarks use fictional data. Results describe individual checks. End-to-end agent efficiency is still under evaluation.

[Repository](https://github.com/redsandr/fskill) · [Interactive showcase](https://fskill-umber.vercel.app) · [Release history](https://github.com/redsandr/fskill/blob/main/docs/release-history.md) · [Evaluation results](https://github.com/redsandr/fskill/blob/main/evals/RESULTS.md)

## Selected research projects

### [RAG Variance Explainer](https://github.com/redsandr/rag-variance-explainer)

A retrieval-augmented generation system that explains movements in financial metrics using SEC 10-K and 10-Q filings, with page-level citations. The retrieval pipeline combines query expansion and cross-encoder reranking across four sectors.

**Reported evaluation:** Recall@10 0.81 · MRR 0.54 · strict faithfulness 74.24% (restaurant evaluation) · 56 filings from 7 companies.

[Code and experiments](https://github.com/redsandr/rag-variance-explainer) · [Live demo](https://rag-variance-explainer.vercel.app)

### [Cognifi](https://github.com/redsandr/cognifi)

A rule-based NLP system for identifying cognitive biases in Indonesian retail investor text, including FOMO, loss aversion and confirmation bias. The project's evaluation reports 94.7% accuracy.

[Research and code](https://github.com/redsandr/cognifi)

## Other work

| Project | Description |
| --- | --- |
| [fskill-showcase](https://github.com/redsandr/fskill-showcase) | An interactive guide to finance checks, evidence and correction previews. |
| [Portfolio](https://github.com/redsandr/rihhadatul-aimi-portfolio) | Personal portfolio and project overview. |
| [Sebastianisme](https://github.com/redsandr/Sebastianisme) | An exploration of objective reality, reasoning and systemic bias. |

## Methods & tools

Python · pandas · NumPy · openpyxl · scikit-learn · NLP · RAG · agent evaluations · Streamlit · Next.js
