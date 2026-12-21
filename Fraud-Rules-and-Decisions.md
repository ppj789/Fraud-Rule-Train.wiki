# Fraud Rules and Decisions

## Sample catalog

| Rule | Criteria in the local demo |
| --- | --- |
| High amount v1 | A ZAR amount of R10,000.00 or more. |
| Overnight withdrawal v1 | A withdrawal occurring from 22:00 UTC inclusive to 04:00 UTC exclusive. |

The default active withdrawal journey v1 runs the amount rule, then a decision stage. The demo also has a Platinum withdrawal route with its own synthetic R25,000 minimum and regression catalogue. The shadow journey v2 runs the amount rule and the overnight rule before deciding. Each applicable rule can contribute a reason. A completed decision is flagged if any stage matched.

A transaction can have both active and shadow executions. Each record retains the pinned journey version, the status, the stage results and timing, and the matched rule versions and reasons. A failed execution has no fraud outcome. Only the active execution generates the downstream outcome event.

The Everyday withdrawal shadow includes the unusual-account withdrawal rule. Its default multiplier is three and its minimum history is ten prior withdrawals in the same currency. The demo uses fixed prior profiles so that repeated regression runs stay comparable.

## Version changes

The catalog export lists the category deployments and all rule and journey versions. Rule behavior is implemented in typed Java classes, with JSONB parameters per published version. Journey definitions reference exact rule versions.

In the local console, the Rules tab creates and revises typed rules. The Journeys tab lets you add, remove, reorder, and select versions of rule stages. Publishing creates an immutable shadow revision. Run the regression catalogue before promoting. The API verifies that a passing run belongs to both currently deployed versions and the current set of cases before promoting the exact shadow revision. The rule catalogue counts distinct deployed journeys and shows matches and evaluations over seven days. Archived rules are hidden from new work while pinned versions remain usable. Existing executions keep their original versions. Shared deployments need authenticated configuration management.
