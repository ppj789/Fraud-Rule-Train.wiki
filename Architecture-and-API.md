# Architecture and API

One Spring Boot application owns screening, the read API, and the packaged Angular console. The Java packages follow the feature boundaries. `screening` owns intake, execution, and queries. `rules` owns typed rule evaluation. `messaging` owns RabbitMQ topology, listeners, and the PostgreSQL outbox.

```mermaid
flowchart LR
    S[Simulator or producer] --> Q[Transaction queue]
    Q --> I[Transaction intake]
    I --> P[(PostgreSQL)]
    P --> R[Outbox relay]
    R --> J[Journey execution queue]
    J --> E[Journey evaluator]
    E --> P
    R --> O[Authoritative decision queue]
    P --> A[Read API and console]
```

## Transaction boundaries

1. Intake validates the event and inserts the normalized payload with the unique producer event ID. The same database transaction pins the active and shadow version assignments and schedules each execution in the outbox.
2. The relay publishes each processing job. The worker locks the execution, evaluates the pinned journey stages in order, and stores the result. The active decision and its outgoing message commit together.
3. The listener acknowledges successful processing after the service call commits. Replayed events and executions reuse the existing records. A changed payload under a used event ID is rejected and quarantined.
4. Broker-confirmed publishes are marked sent. Outbox sends can repeat following a crash, so downstream consumers can use the stable message ID to deduplicate. Execution failures retry and then record a terminal failure for that execution. Shadow failure leaves the active result intact.

The router checks transaction category and optional account tier. A tier can belong to one audience journey per category, and the category default handles unassigned tiers. Account type is context. The selected deployment pins the active and shadow versions at intake. Audience updates invalidate a previous regression qualification for that journey.

## Data and retrieval

PostgreSQL stores rule versions, journey versions, category deployment assignments, transaction events, journey executions, and outbox messages. JSONB represents rule parameters, stage definitions, and recorded stage evidence. Flyway protects published versions from updates and deletes.

The API returns transaction details with both executions, individual decisions, a paginated list of authoritative flags, aggregate comparison counts, and a downloadable catalog. The [README API table](https://github.com/ppj789/Fraud-Rule-Train#api-and-broker) is the endpoint reference.
