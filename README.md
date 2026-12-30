[![PromptBench — See which answers changed after a prompt edit. Scripted comparison, 53 of 81 cases passed originally and 72 of 81 after revision.](overview-card.svg)](#offline-benchmark)

![Python](https://img.shields.io/badge/Python-244C78?style=flat&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-245ECB?style=flat&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-15253E?style=flat&logo=react&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-13597D?style=flat&logo=sqlite&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=flat&logo=fastapi&logoColor=white)

**Which answers changed when the prompt changed?** PromptBench runs two prompt versions on the same examples. Reviewers can trace each change to the input, expected answer, generated output and scoring rule before approving a revision.

[Benchmark](#offline-benchmark) · [Case inspector](#case-inspector) · [Architecture](#architecture) · [Engineering](#engineering) · [Access](#source-availability)

[![PromptBench dashboard with task performance, failure categories and experiment history](PromptBench-Dashboard.jpg)](PromptBench-Dashboard.jpg)

*The dashboard combines five offline experiments. The benchmark below compares a single pair of runs.*

## The business problem

An updated routing prompt fixes several invoice tickets. Did it also send any delivery questions to billing? A higher overall score can hide a regression in a category the support team relies on.

| Review task | What to inspect in PromptBench | Decision |
| --- | --- | --- |
| Route support requests | Compare both labels for the same ticket | Investigate a misroute before approving the change |
| Extract structured data | Check JSON Schema and required fields | Identify outputs a downstream service would reject |
| Answer from a reference | Inspect responses to questions with missing evidence | Check whether the responder should decline |

## Offline benchmark

**19 more cases passed. No previously passing case failed.** The pass rate rose by 23.46 percentage points.

| Measure | Original | Revision |
| --- | ---: | ---: |
| Passed | 53 / 81 | 72 / 81 |
| Pass rate | 65.43% | 88.89% |
| Failed | 28 | 9 |
| Mean score across checks | 67.90% | 89.51% |

A case passes only if every required check succeeds. The mean score gives partial credit. A response can therefore score well and still fail a required field check.

**How to read the result.** Both versions used the same scripted offline responder and development cases. Of 108 fictional business examples across nine task families, 81 were used here and 27 were held out. These figures cannot establish live model quality, savings or performance on unseen inputs.

## Case inspector

[![Two prompts return the expected access label for the same sign-in ticket](PromptBench-Comparison.jpg)](PromptBench-Comparison.jpg)

**Follow one ticket.** Read the sign-in request above, check the expected category and compare both responses. Both versions returned the correct access label. Keeping unchanged cases visible helps reviewers identify behavior worth preserving.

**Trace a failure.** On a different ticket, the scripted responder read the list of possible labels as part of an invoice question and chose shipping. The next experiment would isolate the customer text and rerun both the failing invoice example and the previously passing delivery cases.

| Remaining failures in the revision | Count |
| --- | ---: |
| Classification | 5 |
| Unsupported questions | 2 |
| Email | 1 |
| Summary | 1 |

## Architecture

```mermaid
flowchart TD
    UI["React experiment workspace"] --> API["FastAPI validation and budget checks"]
    API --> RUN["Experiment runner"]
    RUN --> OFF["Scripted responder"]
    RUN --> LIVE["Configured model API"]
    OFF --> RULES["Deterministic checks"]
    LIVE --> RULES
    REF["Expected answer"] --> RULES
    RULES --> RESULTS["Per-case results"]
    RULES --> JUDGE["Optional rubric judge"]
    JUDGE --> RESULTS
    RESULTS --> STORE[("SQLite or PostgreSQL")]
    STORE --> REVIEW["Compare runs and review changes"]
```

The generator receives the task and model settings. Reference answers stay on the evaluation side of the workflow to prevent answer leakage. Each case retains its result for comparison across prompt versions. Reviewers can also inspect response time and, when usage and pricing are available, cost.

## Engineering

### Technology stack

| Layer | Technology | Why it matters |
| --- | --- | --- |
| Experiment editor | React, TypeScript, CodeMirror | Keep prompt versions and case inputs visible during review |
| Analysis | Recharts | Show changes by task and failure category |
| Execution | Python, FastAPI, Pydantic, HTTPX | Validate inputs and coordinate requests to a configured provider |
| Persistence | SQLite or PostgreSQL | Support local experiments and service deployments |
| Development | Pytest, Docker Compose, GitHub Actions | Define repeatable tests and build workflows |

### Evaluation design

- **Structured outputs.** Exact and normalized matching, JSON Schema, required fields and regular expressions catch format errors. Passing the schema alone cannot establish factual correctness.
- **Task-specific checks.** Numeric tolerance, keyword and length rules make individual failures inspectable. An optional rubric judge supports tasks where simple rules leave ambiguity.
- **Release decisions.** Configurable thresholds cover pass rates, errors and regressions. Human review lets a team assess the severity of each change.

### Testing and limits

| Check | Recorded outcome | Scope |
| --- | ---: | --- |
| Software tests | 33 passed | Application behavior during development |
| Synthetic safety probes | 32 / 36 outputs passed | Separate offline run across nine probes |
| Paired prompt evaluation | 72 / 81 revised cases passed | Same 81 development examples for each version |

The public showcase documents the development results and interface. Raw test logs and the private runner are unavailable here. The four safety misses warrant individual review. A next step would be to freeze the rubric, compare both prompts on held-out examples and review disagreements with a human evaluator.

**Data handling.** The examples use fictional inputs. A configured model endpoint may receive task content. Review provider policies and remove confidential details before testing a live integration.

## Source availability

This repository contains public documentation and screenshots. The application source and builds remain private. For a walkthrough, ask to see a paired evaluation and trace a failed case from the dashboard to the scoring rule.

No open-source license is granted.

---

[Fardin Awati](https://github.com/Faradin94) · Applied AI engineering · India · [LinkedIn](https://www.linkedin.com/in/mr-fardin-a-47b167175) · [Discuss PromptBench](mailto:fardinawati82@gmail.com?subject=PromptBench%20walkthrough)

<sub>© 2026 Fardin Awati. Third-party materials retain their original licenses.</sub>
