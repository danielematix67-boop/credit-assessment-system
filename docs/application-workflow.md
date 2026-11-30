# Application Workflow and Streamlit Interface

This document describes the user-visible application path implemented under `app/` and the workflow orchestration under `src/agents/workflow/`. For a module-by-module description of the Streamlit package, including the distinction between active and currently unwired modules, see [`application-layer.md`](application-layer.md).

## Application entry point

The Streamlit entry point is `app/streamlit_app.py`. It configures the page, applies styles, renders the sidebar and header, shows the workflow overview, obtains the selected input source, renders the Run Assessment action, executes the workflow when requested, stores the latest result in Streamlit session state, and renders the results.

The application is a presentation and orchestration layer. It delegates assessment and reporting to the workflow and services in `src/`.

## Current input experience

The Streamlit application uses **Excel Upload as the sole input source**. There is no built-in demo scenario in the Streamlit input interface.

The uploaded `.xlsx` workbook provides the domain input objects:

- Customer Profile
- Financial Analysis
- Behavioural Analysis
- Debt Sustainability

### Excel Upload

The Excel path is scenario-driven. The loader requires `Financial Analysis`; `Customer Profile`, `Behavioural Analysis` and `Debt Sustainability` are optional domain sheets. Optional `Shareholders`, `Relevant Events` and `Credit Facilities` sheets enrich Customer Profile context. A workbook may also include a documentation-only `README` sheet, which is ignored by the domain loader.

Each domain sheet uses `scenario_id` to identify the case. The UI loads all valid scenarios, presents a scenario selector, previews the mapped domain inputs and then executes only the selected scenario.

The workbook defines its own `scenario_id` values and intended outcomes. These are data-level examples, not identifiers hard-coded into the application workflow. Scenario content can evolve independently from the application code as long as the workbook contract is preserved.

See [`excel-scenario-input.md`](excel-scenario-input.md) for the workbook contract, supported fields and validation rules. The optional Centrale dei Rischi exposure fields in `BehaviouralData` are described in [`behavioural-analysis.md`](behavioural-analysis.md); they are contextual reporting/UI data and are not behavioural rule inputs.

## Reporting modes

The sidebar exposes the reporting mode used to construct the workflow:

- **Deterministic** — uses `DeterministicReportGenerator` without an LLM.
- **Gemini + Fallback** — uses the Gemini-backed `LLMReportGenerator` and the deterministic generator as fallback. A Gemini API key is required.
- **Ollama + Fallback** — uses the Ollama-backed `LLMReportGenerator` and deterministic fallback. Host and model configuration are required. The LLM output is normalized and validated against the four-area narrative contract; common Ollama formatting such as `<think>` blocks, Markdown headings and numbered headings is handled before structural validation.

These modes affect report generation only. All modes execute the deterministic assessment first. **Availability depends on the runtime:** local execution exposes all three modes, while Streamlit Community Cloud exposes only Deterministic and Gemini + Fallback; Ollama requires a separately running local service and is not offered by the hosted demo. Provider configuration is read through `app/config.py` and may be supplied through deployment/environment settings.

## Execution sequence

The application calls `execute_assessment()`, which creates a workflow through `app/workflow/assessment_workflow_factory.py` and invokes `app/workflow/runner.py`.

The workflow in `src/agents/workflow/assessment_workflow.py` performs these steps in order:

1. Generate execution identity and capture start time.
2. Run `CreditAssessmentCaseService.assess()` with the position and domain inputs.
3. Run `CaseAnalysisAgent` on the resulting credit case.
4. Run `ReportingAgent` on the structured analysis.
5. Capture generator/fallback information and elapsed times.
6. Return an `AssessmentWorkflowResult` containing the case, analysis, report and execution metadata.

The reporting stage is downstream of assessment and analysis. A provider or report-generation issue does not recalculate the deterministic case result. `AssessmentWorkflow` records a UUID execution ID, a UTC start timestamp, the selected reporting mode, generator/fallback metadata and separate assessment, analysis, reporting and total elapsed times in `ExecutionMetadata`. These fields describe execution provenance and do not participate in credit decisioning.

## Executive Narrative contract

The application always renders four assessment areas in this order: Customer Profile, Financial Analysis, Behavioural Analysis and Debt Sustainability. LLM-backed reporting is required to return one prose paragraph for each area. The Ollama prompt uses explicit section markers (`Customer Profile:`, `Financial Analysis:`, `Behavioural Analysis:`, `Debt Sustainability:`) to make the contract robust for local models. If the provider output remains structurally invalid or otherwise fails reporting validation, the deterministic fallback is used without changing the underlying assessment.

## Results presentation

The results package under `app/ui/results/` renders the stored workflow result. The current experience includes:

- an executive assessment header and summary metrics (total rule results, triggered rules and non-evaluable rules);
- a **Why this assessment status?** section containing the deterministic rationale returned by `FinalAssessmentService`;
- contributing risk macro-areas, with their status and triggered rule evidence (rule ID, indicator, severity, observed value, configured threshold and reason when available);
- an expandable list of final-assessment limitations when macro-areas are non-evaluable;
- reporting provenance, including selected mode and fallback information when available;
- a deterministic Rule Engine evidence dashboard with macro-area cards;
- filters for rule status, severity, assessment area and sort order;
- individual rule details and indicator/evidence views;
- the Executive Narrative.

The Behavioural Analysis detail view can also display the optional Centrale dei Rischi reference date and exposure breakdown. The figures are supplied by the workbook, are shown as context, and do not create rule findings or change the assessment. Where the complete breakdown is available, the UI can show a reconciliation difference between the total and its components.

The rationale is part of `FinalAssessment` (`status_rationale`) and is produced in the same decision branches that assign the final status. The Results page reads it from `result.credit_case.final_assessment`; it does not ask the reporting model to explain or infer the decision. Contributing areas are selected from `risk_sections`, and the displayed rule details are taken from each section's existing evidence.

The UI may count or format evidence for presentation, but it does not recalculate thresholds, rule severity, section status or final assessment. If a rationale is absent (for example, for a legacy or incomplete result), the page displays an availability note rather than fabricating an explanation.

## Session state and reruns

After a successful run, the application stores the latest workflow result, position, input mode and reporting mode in Streamlit session state. The results view reads this stored result, allowing the page to render the latest completed assessment across Streamlit reruns.

The application currently demonstrates a single latest result in the session. This is not a persistent assessment-history or audit-trail implementation.

## Error handling

Workflow construction and assessment execution are wrapped in application-level error handling. Errors are displayed in the Streamlit interface and stop the current execution path. Reporting-provider errors may instead be handled by `ReportingAgent` and its configured deterministic fallback, depending on the selected mode and failure type.

## Extension guidance

When changing the application experience:

- keep deterministic business logic in `src/`;
- keep Streamlit controls and rendering in `app/ui/`;
- keep application workflow construction in `app/workflow/`;
- pass structured domain inputs into the workflow rather than duplicating assessment calculations in the UI;
- update the reference Excel workbook when the input contract or demonstration data changes;
- test both workflow behaviour and display behaviour where the change crosses those boundaries;
- update this document when the user-visible input, reporting modes, execution sequence or results layout changes.
