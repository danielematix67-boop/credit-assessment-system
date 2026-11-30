# Credit Assessment System

> A prototype for credit-quality monitoring and analytical support, built on deterministic assessment rules and optional AI-assisted reporting.

[![Python](https://img.shields.io/badge/Python-supported%20by%20CI-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit)](https://streamlit.io/)
[![Tests](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest)](https://pytest.org/)
[![Lint](https://img.shields.io/badge/lint-Ruff-D7FF64)](https://docs.astral.sh/ruff/)

**The deterministic engine assesses; AI helps explain.**

[**Open the live demo**](https://credit-assessment-system.streamlit.app/)

---

## Purpose

Credit Assessment System supports the review of a counterparty's credit quality by bringing selected risk indicators and supporting information into a structured assessment.

The prototype covers four analytical areas:

- **Customer Profile:** counterparty information and relevant risk context, including EWS-related data.
- **Financial Analysis:** configured indicators derived from financial information.
- **Behavioural Analysis:** internal behavioural indicators and a limited descriptive snapshot of available Centrale dei Rischi (CR) exposures.
- **Debt Sustainability:** configured indicators related to debt-service capacity.

The system evaluates configured rules, preserves the related evidence and aggregates the results into macro-area and overall assessments. It is designed to support analysts and monitoring teams—not to replace professional judgement, formal credit processes or an institution's official EWS infrastructure.

## How it works

```text
Excel workbook
     |
     v
Input validation and mapping
     |
     v
Domain models
     |
     v
Deterministic rule engine
     |
     v
Macro-area assessment
     |
     v
Final assessment and rationale
     |
     v
Structured case analysis
     |
     v
Optional AI-assisted reporting
     |
     v
Streamlit results
```

The deterministic workflow is the source of truth. Rules produce one of three explicit outcomes:

- `TRIGGERED`: the configured condition is met.
- `NOT_TRIGGERED`: the rule was evaluated and the condition is not met.
- `NOT_EVALUABLE`: the evidence is missing or unsuitable for evaluation.

The reporting layer consumes structured assessment evidence. It may organise and explain findings, but it cannot calculate rules, change severity or modify macro-area or final assessment statuses. A deterministic fallback keeps reporting available when an LLM provider fails or returns output that does not meet validation requirements.

## Current scope and limitations

The application currently processes a selected scenario from an uploaded Excel workbook. It does not provide continuous scheduled monitoring, direct integration with core banking systems or Banca d'Italia, persistent historical tracking, or autonomous credit decisions.

Centrale dei Rischi information is currently limited to a descriptive exposure snapshot supplied in the workbook. EWS scores and related fields are contextual unless a specific configured rule evaluates them. These boundaries are intentional and are described in [the business scope](docs/credit-monitoring-scope.md).

Demonstration workbooks contain synthetic data. Do not upload or commit confidential banking information to the public demo or repository.

## Try the application

**Hosted demo:** [credit-assessment-system.streamlit.app](https://credit-assessment-system.streamlit.app/)

To run locally:

```bash
git clone https://github.com/danielematix67-boop/credit-assessment-system.git
cd credit-assessment-system
python -m venv .venv
```

Activate the environment:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

Install dependencies and start Streamlit:

```bash
python -m pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

Use a Python version supported by the repository's CI workflow. The application accepts a structured `.xlsx` workbook: `Financial Analysis` is required; the other domain and detail sheets are optional. Select a `scenario_id`, review the mapped inputs and run the assessment.

See [Getting Started](docs/getting-started.md) for the complete setup and [Excel Scenario Input](docs/excel-scenario-input.md) for the workbook contract.

## Project structure

```text
app/       Streamlit interface and workflow orchestration
config/    YAML rule catalogues and final-assessment policy
src/
  agents/  Case analysis, reporting and workflow orchestration
  comments/Deterministic rule explanations
  config/  Configuration models and loaders
  engine/  Rule execution
  llm/     LLM abstractions and providers
  models/  Domain and workflow models
  rules/   Rule abstractions, discovery and implementations
  services/Assessment and workflow services
docs/      User, business and technical documentation
examples/  Synthetic demonstration inputs
tests/     Unit, integration, workflow and application tests
```

## Quality checks

Run the repository checks locally:

```bash
python -m ruff check .
python -m mypy src
python -m pytest --cov=src --cov-report=term-missing --cov-fail-under=95
```

The CI workflow is the authoritative reference for supported Python versions, commands and quality gates. Tests requiring a separately running Ollama service are excluded from the default test run.

## Documentation

Start with the guide that matches your purpose:

| If you want to… | Read |
|---|---|
| Understand the business problem and project boundaries | [Credit Monitoring Scope](docs/credit-monitoring-scope.md) |
| Install and run the application | [Getting Started](docs/getting-started.md) |
| Understand components and data flow | [Architecture](docs/architecture.md) |
| Understand the Excel input format | [Excel Scenario Input](docs/excel-scenario-input.md) |
| Inspect rule configuration and implementation | [Rule Development](docs/rules.md) |
| Understand assessment correctness and edge cases | [Validation](docs/validation.md) |
| Understand the test strategy and quality gates | [Testing](docs/testing.md) |
| Understand AI reporting and deterministic fallback | [Reporting](docs/reporting.md) |
| Review data-handling constraints | [Security and Data Handling](docs/security-data-handling.md) |
| Review the rationale behind key design choices | [Architecture Decisions](docs/architecture-decisions.md) |

The [documentation index](docs/README.md) provides the recommended reading order and the responsibility of each document.

---

## Design principles

1. **Deterministic decision authority:** assessment outcomes come from explicit, testable rules and policy.
2. **Evidence traceability:** findings retain their rule-level context and evaluation outcome.
3. **Explicit missing-data semantics:** unavailable evidence is not treated as a normal result.
4. **Separation of concerns:** ingestion, assessment, analysis, reporting and presentation have distinct responsibilities.
5. **Bounded AI use:** language models support communication; they do not make or modify credit assessments.
6. **Honest scope:** implemented capabilities are distinguished from possible future extensions.
