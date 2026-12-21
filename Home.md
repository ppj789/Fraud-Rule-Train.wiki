# Fraud Rule Train

Fraud Rule Train is an event-driven Java and Spring Boot service for the Capitec Fraud Rule Engine assessment. It screens categorized transactions with versioned journeys and lets a reviewer compare the authoritative outcome with a shadow result.

## Review the implementation

The [repository README](https://github.com/ppj789/Fraud-Rule-Train#readme) has build, run, test, and API instructions. The local Docker stack includes an Angular operations console with Rules, Journeys, Simulate, Overview, and Investigate, backed by PostgreSQL and RabbitMQ.

- [[Project Scope|Project-Scope]] records the brief and what the assessment release covers.
- [[Architecture and API|Architecture-and-API]] follows an event through intake, messaging, evaluation, decision storage, and retrieval.
- [[Fraud Rules and Decisions|Fraud-Rules-and-Decisions]] explains the delivered rules, their boundaries, and the JSONB catalog.
- [[Local Demonstration and Verification|Local-Demonstration-and-Verification]] gives sample cases and verification notes.
- [[Transaction Events and Regression Tests|Transaction-Events-and-Regression-Tests]] describes gateway context, incident fixtures, and promotion checks.
- [[Versioned Screening Journeys|Versioned-Screening-Journeys]] records the design proposal and alternatives that informed the implementation.
- [[Delivery Plan and Roadmap|Delivery-Plan-and-Roadmap]] tracks the submission check and possible extensions.
