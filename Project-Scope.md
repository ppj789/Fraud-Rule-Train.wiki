# Project Scope

## Assessment brief

Process categorized transaction events, apply several criteria to flag potential fraud, store the results, and expose them through an API. The submission needs production-grade code, a runnable Dockerfile, a README with build, run, and test instructions, and a GitHub link.

## Delivered scope

- Consume categorized events from RabbitMQ. The local HTTP simulator acts as a producer for synthetic data.
- Screen deposits and withdrawals using versioned journeys and 14 seeded rule definitions. An optional account product tier can select an audience journey shared by personal and business accounts. Operators can add tiers and choose up to eight for each audience.
- Run an active and a shadow journey and retain their decisions, stage outcomes, and rule versions. Produce the authoritative downstream event through the outbox.
- Handle duplicate deliveries, quarantine conflicting event IDs, and preserve a successful active result if the shadow execution fails.
- Retrieve individual decisions, page through authoritative flags, compare outcomes, and export the rule and journey catalog through the API. The local console can create typed rule revisions, assemble them visually, and promote a shadow journey after its current regression catalogue passes.
- Run a single Spring Boot application with the Angular console, RabbitMQ, and PostgreSQL in Docker Compose.

The upstream producer supplies the category and a stable UUID for each event. Screening can proceed asynchronously after the transaction is accepted upstream. A flag signals potential fraud for review. The local sample data is synthetic. Shared deployments need identity, authorization, and data-retention decisions.

See [[Delivery Plan and Roadmap|Delivery-Plan-and-Roadmap]] for additional categories, configuration management, and historical rules.
