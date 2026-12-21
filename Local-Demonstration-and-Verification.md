# Local Demonstration and Verification

Use the [README](https://github.com/ppj789/Fraud-Rule-Train#build-and-run) for the exact Docker and test commands. Open the console after Compose reports the application healthy.

| Simulator sample | Active v1 | Shadow v2 |
| --- | --- | --- |
| Overnight withdrawal | Clear | Flagged by the overnight window |
| High-value withdrawal | Flagged by the amount threshold | Flagged by the amount threshold |
| Daytime withdrawal | Clear | Clear |

Before sending a sample, **Applicable journeys** shows the active and shadow versions that will screen it. For an account tier with a matching audience, the category default appears as a fallback. Changing the category or tier updates the preview. The remaining event fields are available to the screening rules.

Open the selected transaction in Investigate to inspect the two journey versions and match reasons. The Rules tab manages rule definitions. Open Journeys and filter the catalogue by category, tag, or a search term such as a tier name. Select a journey to view its rule sequence, publish a shadow version, run saved regressions, and promote the tested version. Use **Edit tags** to update the catalogue tags and **All journeys** to return to the same filters.

**Overview** groups executions by journey and by active or shadow role. Select the last hour, 24 hours, seven days, or 30 days. The time window uses when the service received the transaction. The dashboard shows flagged, clear, failed, and pending counts, a breakdown by journey, and activity by interval. Pending executions waiting five minutes or more are highlighted as delayed. The flag rate divides flagged executions by completed executions. Use **View recent failures** to open the failed executions filter in Investigate.

The local Compose stack enables the simulator and fixtures. A fresh production-profile Docker stack starts with an empty catalogue and the simulator disabled. The tests also verify the dev and stage schemas and confirm an existing local V8 database upgrades without overriding its configuration.

## Local checks

- The Dockerfile built successfully. Compose started the API, PostgreSQL, and RabbitMQ and reported readiness.
- The API accepted a synthetic R2,500 withdrawal at 23:15 UTC. Active v1 completed clear, Shadow v2 completed flagged, and the comparison counted the disagreement.
- A headless Edge walkthrough checked all 12 rules, archive and restore, journey and version switching, rule filtering, normalized gateway JSON, incident capture, and promotion after regressions passed. It verified that a regression run created no live transaction and checked mobile layout.
- Maven verification passed four unit tests and fourteen PostgreSQL/RabbitMQ integration tests. The integration checks cover intake, authoritative outcome publishing, retries, conflicts, shadow failure isolation, time-windowed metrics, and rejecting promotion with stale or missing comparison evidence.

The browser verified the default and Platinum outcomes for the same R12,500 withdrawal. It also added a tier with a description, created and edited a journey audience, and ran the same tier through the same journey for personal and business accounts.

The account habits browser walkthrough sent identical R2,500 withdrawals through the three Bronze sample accounts and passed the five Everyday regression cases. The integration suite also verified that an audience wins over the category default and that a conflicting audience edit rolls back.

The journey catalogue browser walkthrough verified search, category and tag filters, persisted tag edits, and opening the builder from both the catalogue and Investigate. An integration test verified that editing tags preserves the deployed versions and current shadow regression evidence.

A reviewer should run the README steps from the submitted GitHub checkout once the code and wiki are published.
