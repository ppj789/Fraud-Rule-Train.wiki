# Delivery Plan and Roadmap

## Assessment delivery

- [x] Build and start the API, PostgreSQL, and RabbitMQ in Docker Compose.
- [x] Screen synthetic deposits and withdrawals with versioned active and shadow journeys and store explainable decisions.
- [x] Add local Rules, Journeys, Simulate, Overview, and Investigate views, with visual journey editing and shadow-to-active promotion.
- [x] Document build, run, testing, and API entry points in the repository README.
- [ ] Publish the reviewed repository and wiki, and verify the submission link from a fresh checkout.

## Where to take it next

| Trigger | Possible next step |
| --- | --- |
| Operators need frequent configuration changes. | Add an authenticated change workflow with validation, an audit history, and controlled activation and rollback. |
| Another transaction category needs different screening. | Deploy a separate versioned journey and include it in the local simulation and comparison fixtures. |
| Fraud analysts need history-sensitive rules. | Define event-time windows and late-arrival behavior before adding velocity rules. |
| The team wants to measure detection accuracy. | Pair completed screening decisions with confirmed investigation outcomes. |
| Operators need rollout or historical experiments. | Add deterministic canary routing and explicit replay executions with independent audit records. |
| Journeys need branching. | Extend the visual builder with an allowlisted gateway once a concrete screening route requires one. |

[[Versioned Screening Journeys|Versioned-Screening-Journeys]] contains the original design alternatives.
