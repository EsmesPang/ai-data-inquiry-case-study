# AI-Powered Data Inquiry
### A case study in reliable LLM-driven data access

> **Project status:** Independently designed and developed by me during my internship as an enterprise prototype. I assisted the company developer with deployment and subsequent handover.
>
> This repository is an anonymised technical case study, not the original application or a runnable reproduction. All illustrative data and examples below are fictional. Employer names, proprietary source code, actual schemas, credentials, internal configurations and operational data are excluded.

## 1. The problem

Business users needed to retrieve structured information using natural language without having to write SQL. A language model can interpret intent well, but its output may be incomplete, semantically incorrect or incompatible with the user's permissions.

The objective was to combine the flexibility of an LLM with deterministic execution controls, so that a natural-language request would not become an unrestricted instruction to the database.

## 2. Individual ownership and contributions

- Developed the multi-stage natural-language inquiry workflow, including data-source selection, structured query planning and validation before execution.
- Integrated OpenAI and Anthropic model APIs, and compared response behaviour and inference cost across representative requests.
- Investigated inaccurate AI-generated plans and introduced deterministic validation checks to address observed failure cases.
- Supported migration from the original Node.js implementation to a different backend runtime by evaluating functional equivalence across identical requests and access contexts.
- Assisted the developer with deployment and prepared technical handover documentation.

## 3. System architecture

The diagram is a simplified, anonymised representation of the workflow.

```mermaid
flowchart TD
    A["Natural-language question"] --> B["LLM: select relevant data source"]
    B --> C["LLM: generate structured query plan"]
    D["Approved data definitions and business rules"] --> B
    D --> C
    C --> E{"Deterministic validation"}
    D --> E
    F["Trusted user access context"] --> E
    E -->|"Valid and permitted"| G["Compile controlled read-only query"]
    E -->|"Unsupported or inconsistent"| H["Reject or request clarification"]
    G --> I["Execute against authorised data source"]
    I --> J["Return results"]
```

The important boundary is between **probabilistic reasoning and deterministic execution**. The model proposes a plan; the application checks constraints before allowing a database operation. A plan should not be accepted merely because it looks syntactically correct.

| Layer | Responsibility |
| --- | --- |
| Intent and data-source selection | Identify the information requested and relevant approved data categories. |
| Structured planning | Express the request as a constrained plan instead of unrestricted SQL. |
| Validation | Check semantic consistency, supported operations and permitted access scope. |
| Execution | Compile and run controlled read-only queries only after validation. |
| Response | Return the results or explain why the request cannot be executed. |

## 4. Reliability: from failure to guardrail

During scenario testing, an AI-generated plan misinterpreted the required reporting-currency basis. A query could be syntactically valid while providing a semantically incorrect aggregation.

I addressed the failure by introducing a deterministic validation rule before SQL execution and retesting representative variations of the request. The objective was to make the required constraint part of the workflow rather than depending only on model instructions.

**Illustrative example (synthetic, not an original business request or database schema):**

| Request | Proposed plan | Expected validation behaviour |
| --- | --- | --- |
| "Show total sales in the reporting currency." | Sum original transaction amounts across currencies | Reject: the requested basis is inconsistent with the proposed aggregation. |
| Same request, rephrased | Sum reporting-currency amounts, using a supported definition | Allow only if the definition and user access are valid. |
| "Show information outside my authorised scope." | Request a source outside permitted access | Reject before execution. |

This illustrates why correctness needs both semantic validation and access control. It is not a disclosure of the original implementation or a claim that the example table exists in the deployed system.

## 5. Evaluation and operational considerations

- **Functional correctness:** compared representative questions against expected data-selection and query behaviours.
- **Safety:** checked unsupported or inconsistent plans and verified that the read-only execution path respected user access.
- **Model comparison:** evaluated different model providers against comparable requests and reviewed response behaviour and inference cost.
- **Migration:** assessed functional equivalence under the same request and access context, rather than assuming that a rewritten backend behaves identically.
- **Status:** the project was an enterprise prototype, and I assisted the company's developer with deployment; I do not report unverified adoption, production latency or business ROI.

## 6. Engineering lessons

Structured outputs alone are not a correctness guarantee. Schema validation can check shape, but a plan may still misunderstand an aggregation, a currency basis or an access boundary. I learned to separate model reasoning from execution and enforce critical constraints deterministically, with targeted regression checks whenever a real failure revealed a missing rule.
