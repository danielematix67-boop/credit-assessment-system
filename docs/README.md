# Documentation

This directory contains the business, user and technical documentation for Credit Assessment System.

## Recommended reading paths

### Project evaluator

1. [README](../README.md) — purpose, capabilities and project overview.
2. [Credit Monitoring Scope](credit-monitoring-scope.md) — business problem, analytical dimensions and current limitations.
3. [Architecture](architecture.md) — system components and assessment flow.
4. [Reporting](reporting.md) — deterministic evidence, optional LLM generation and fallback.
5. [Validation](validation.md) — correctness requirements and assessment invariants.
6. [Testing](testing.md) — test strategy and automated quality gates.
7. [Architecture Decisions](architecture-decisions.md) — rationale for significant design choices.

### Application user

1. [Getting Started](getting-started.md) — installation and local execution.
2. [Excel Scenario Input](excel-scenario-input.md) — workbook structure, fields and validation.
3. [Application Workflow](application-workflow.md) — user-facing execution and results flow.

### Developer

1. [Architecture](architecture.md) — module boundaries and data flow.
2. [Rules](rules.md) — end-to-end rule lifecycle and implementation checklist.
3. [Validation](validation.md) — input, rule and assessment invariants.
4. [Testing](testing.md) — test selection and quality checks.
5. [Reporting](reporting.md) — evidence contract and reporting integration.
6. [Architecture Decisions](architecture-decisions.md) — established design constraints.

## Document responsibilities

| Document | Authoritative responsibility |
|---|---|
| [Credit Monitoring Scope](credit-monitoring-scope.md) | Business purpose, analytical scope and implementation limitations |
| [Getting Started](getting-started.md) | Environment setup and first execution |
| [Application Layer](application-layer.md) | Responsibilities and module boundaries in the Streamlit application |\n| [Application Workflow](application-workflow.md) | Current UI flow and user interactions |
| [Architecture](architecture.md) | Components, boundaries and end-to-end data flow |
| [Rules](rules.md) | Rule configuration, implementation, registration and change checklist |
| [Validation](validation.md) | Input validity, evaluation semantics and assessment invariants |
| [Testing](testing.md) | Test organisation, execution and CI quality gates |
| [Reporting](reporting.md) | Structured evidence, narrative generation, grounding and fallback |
| [Excel Scenario Input](excel-scenario-input.md) | Workbook contract and data mapping |
| [Customer Profile](customer-profile.md) | Customer context and profile-specific behaviour |
| [Behavioural Analysis](behavioural-analysis.md) | Behavioural indicators and CR exposure context |
| [Security and Data Handling](security-data-handling.md) | Synthetic data, secrets and information-handling constraints |
| [Glossary](glossary.md) | Domain and technical terminology |
| [Architecture Decisions](architecture-decisions.md) | Rationale for significant architectural choices |\n| [ADR-016](adr-016-complete-rule-evidence-reporting.md) | Decision to preserve complete rule evidence through reporting |\n| [ADR-017](adr-017-rule-implementation-configuration-separation.md) | Separation between declarative rule configuration and Python implementation |

## Documentation conventions

- The source code, configuration and CI workflow are authoritative for implementation details.
- Avoid duplicating rule IDs, thresholds, field inventories or quality-gate values when they can change independently.
- Describe current behaviour separately from limitations and future extensions.
- Keep each topic in its designated document; link to it instead of repeating its full explanation.
- Update documentation when a change modifies a user-facing contract, an architectural boundary or a development procedure.
