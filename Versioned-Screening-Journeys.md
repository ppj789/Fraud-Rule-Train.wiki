# Versioned Screening Journeys

**Status.** Architecture proposal for the event-driven version of Fraud Rule Train. The assessment brief remains the basis for the first delivery.

## Product direction

A screening journey defines which rules run and in which order. Operators can run a second version on the same categorized transaction and inspect where it would change the outcome. One execution supplies the authoritative result. Shadow executions produce comparison evidence for operators.

A reviewer should be able to submit a synthetic transaction, see the active and shadow decisions side by side, inspect their reasons and version IDs, and verify that the broker received one logical authoritative outcome.

## Model and execution

| Concept | Responsibility |
| --- | --- |
| Transaction event | Stores a stable event ID and the normalized, categorized input from the producer. |
| Rule version | References a typed Java rule and holds validated parameters in JSONB. Published versions are immutable. |
| Journey version | Holds an ordered JSONB stage definition with exact rule-version references. Published versions are immutable and exportable as JSON. |
| Deployment | Assigns an existing journey version to a transaction category and role. A category has one active deployment and may have one shadow deployment for the first release. Promotion changes assignments atomically. |
| Journey execution | Pins the selected version and role for one transaction. Re-delivery reuses those assignments even if a promotion happened in the meantime. Records a processing status independently of the fraud outcome. |
| Decision | Records the outcome, matched rule versions, and reasons. A comparison pairs completed active and shadow decisions for the same event. |

Keep one Spring Boot application, RabbitMQ for messaging, PostgreSQL for persisted state, and Docker Compose for the demo. When a transaction is accepted, persist the selected execution assignments. Execute one journey per processing job. Run its stages sequentially in the same worker. Store the decision and authoritative outbox entry in one database transaction. A shadow execution has its own failure and retry path, so it can finish after the active decision has been published.

The first executor needs two stages. A rule-evaluation stage invokes an approved Java rule type. A decision stage combines matches into an outcome. Validate definitions before activation, including referenced rule versions and exactly one terminal decision stage. Add an allowlisted conditional gateway when a concrete journey requires branching.

## Decisions and alternatives

| Decision | Recommended | Alternative 1 | Alternative 2 |
| --- | --- | --- | --- |
| Workflow format | Ordered stages in versioned JSONB. Each stage uses a supported Java implementation. | A bounded directed graph with allowlisted gateways when a journey needs branching. | A BPMN engine when interoperability, timers, or human tasks become requirements. |
| Queue granularity | One processing job per journey. Independent active and shadow execution gives each its own retry boundary. | One job evaluates both journeys for the smallest demo, with shared processing and retry behavior. | One job per stage when individual stages need independent scaling or recovery. |
| Review surface | REST decision and comparison endpoints plus a documented simulator for synthetic events. | A small Angular console for simulation, decision details, and side-by-side comparison. | A full operations console with configuration management, audit history, and reporting. |

## Delivery sequence

1. **Prove the assessment flow.** Accept synthetic events through RabbitMQ, run one active version for one category with two supported rule types, persist the decision, publish the authoritative outcome, and retrieve it over REST. Verify duplicate deliveries, failure handling, and the fresh-clone Docker walkthrough.
2. **Show the difference a journey can make.** Configure a shadow version with a different rule stage. Run both versions on the same event and return their outcomes, reasons, and elapsed times. Count additional flags, removed flags, incomplete pairs, and disagreements. These metrics describe behavioral changes. Measuring detection quality requires confirmed outcomes.
3. **Add the operations console.** Start with an Angular simulator, an execution detail view, and the comparison page. Configuration editing, validation, activation, and rollback belong to a subsequent step with protected write endpoints and an audit record.
4. **Expand on evidence.** Add another category when its logic needs a distinct journey. Define event-time semantics before adding velocity rules. Treat canary routing, explicit historical replay, and a visual editor as follow-on capabilities. Preserve the original decisions across all re-evaluations.

Protect the verified Docker build, README instructions, and reviewer access before adding stretch scope. With the original time budget, the active journey is the first completion milestone, shadow comparison is the first extension, and Angular follows after the backend walkthrough works.
