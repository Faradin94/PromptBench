# PromptBench

**How do you know a prompt change helped?** PromptBench runs two versions against the same examples and shows which answers improved, which broke and which still need work.

![Python](https://img.shields.io/badge/Python-244C78?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-15253E?logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-245ECB?logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-345779?logo=postgresql&logoColor=white)

[Benchmark](#offline-benchmark) · [Case inspector](#case-inspector) · [Architecture](#architecture) · [Engineering](#engineering)

![PromptBench dashboard showing pass rates by task and the distribution of failures](PromptBench-Dashboard.jpg)

*The dashboard summarizes five offline experiments. The comparison below isolates one pair of prompt versions.*

## The business problem

A support team needs to route invoice questions to billing and delivery questions to shipping. A new instruction might fix one category while breaking another. Spot checks can miss that trade-off.

PromptBench keeps the prompt versions, dataset and scoring rules together. A reviewer can compare individual answers before approving a change and check response time and cost when usage and pricing data are available.

## Offline benchmark

**19 additional cases passed out of 81, with zero newly failing cases.**

| Measure | Original | Revision |
| :--- | ---: | ---: |
| Passed | 53 / 81 | 72 / 81 |
| Pass rate | 65.43% | 88.89% |
| Failed | 28 | 9 |
| Mean score across checks | 67.90% | 89.51% |

The pass rate rose **23.46 percentage points**. A case must pass every required check. The mean score allows partial credit.

> Both runs used the same scripted offline responder and development examples. These results demonstrate the evaluation workflow. Live model performance and production savings remain unmeasured.

## Case inspector

![Side-by-side responses for a sign-in ticket with the expected access label](PromptBench-Comparison.jpg)

Both prompts correctly classified the sign-in ticket above. A different ticket exposed a flaw. The scripted responder routed an invoice question to shipping because it scanned the list of possible labels along with the ticket text.

Five of the nine remaining failures involved classification. Two involved unsupported questions, one involved an email and one involved a summary. The next test would isolate the ticket text and rerun the previously passing shipping cases.

## Architecture

```mermaid
flowchart TD
    A[React and TypeScript workspace] -->|REST / JSON| B[FastAPI validation and budget checks]
    B --> C[Experiment runner]
    B <--> D[(SQLite or PostgreSQL)]
    C --> E[Scripted responder or configured model API]
    E --> F[Deterministic checks]
    G[Reference answer] --> F
    F --> H[Case results]
    F --> I[Optional rubric judge]
    I --> H
    H --> D
    D --> J[Analytics and human review]
```

The generator receives the task and model settings. Reference answers stay on the evaluation side so the generator cannot use them to answer the task.

## Engineering

| Capability | Implementation |
| :--- | :--- |
| Prompt experiments | Versioned prompts, paired comparisons and human approval |
| Dataset design | 108 fictional business cases across nine task families, split into 81 development and 27 held-out examples |
| Automated evaluation | Exact and normalized matching, JSON Schema, required fields, regular expressions, numeric tolerance, keywords and length limits |
| AI safety | Nine synthetic probes. A separate offline run passed 32 of 36 outputs. |
| Release checks | Configurable thresholds for pass rates, errors and regressions |
| Software testing | 33 automated tests passed during development |

### Technology stack

- **Interface** — React, TypeScript, CodeMirror and Recharts for editing prompts and inspecting results.
- **Backend** — Python, FastAPI, Pydantic and HTTPX for validation, experiment execution and model access.
- **Storage** — SQLite for local use and PostgreSQL for service deployments.
- **Delivery** — Pytest, Docker Compose configuration and GitHub Actions workflows for repeatable checks.

## Source availability

This public portfolio contains documentation and screenshots only. The application source code and distributable builds remain private. No open-source license is granted.

© 2026 Faradin94. All rights reserved.
