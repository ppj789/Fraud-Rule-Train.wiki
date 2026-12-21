# Transaction Events and Regression Tests

## Current input event

Producers publish a JSON message to the `fraud.events` exchange with the routing key `fraud.transactions`. The simulator is a demo producer. Its HTTP endpoint returns `202 Accepted` and a lookup URL once RabbitMQ confirms enqueueing. Screening finishes asynchronously.

```json
{
  "eventId": "96231301-213c-415b-861b-33727bba7db5",
  "category": "WITHDRAWAL",
  "amount": 12500.00,
  "currency": "ZAR",
  "occurredAt": "2026-12-20T12:00:00Z",
  "account": {
    "accountRef": "demo-account-01",
    "accountType": "PERSONAL",
    "accountTier": "STANDARD"
  },
  "context": {
    "gateway": "DEMO",
    "channel": "ATM",
    "transactionCountry": "ZA",
    "accountCountry": "ZA",
    "newDevice": false,
    "gatewayRiskScore": 20
  }
}
```

| Field | Meaning |
| --- | --- |
| `eventId` | Required producer-assigned UUID. Preserve it when resending the same event. Reusing it with changed data quarantines the delivery. |
| `category` | Required routing category. The demo has deployments for `DEPOSIT` and `WITHDRAWAL`. |
| `amount` | Required positive JSON number with up to twelve whole digits and two fractional digits. Category supplies the direction. |
| `currency` | Required three-letter uppercase currency code. |
| `occurredAt` | Required ISO 8601 instant. Rules use the transaction time in UTC. |
| `account` | Optional account context. When supplied, provide the opaque `accountRef`, the account type, and a tier from the shared catalogue. |
| `context` | Optional normalized producer observations. `gateway`, `channel`, `transactionCountry`, `accountCountry`, `beneficiaryType`, `newDevice`, and `gatewayRiskScore` are independently optional. Country codes have two uppercase letters, `newDevice` is a boolean, and the gateway score is an integer from 0 to 100. |

Gateway adapters map provider-specific fields into this shape. Missing observations remain unknown. A rule requiring one of those observations only matches when the applicable field is present. Simulate shows the normalized event body.

## Current output event

A completed active journey creates a `ScreeningCompleted` event on `fraud.events` using the routing key `fraud.decisions`. The same route carries flagged outcomes and outcomes with an empty match list.

```json
{
  "eventId": "96231301-213c-415b-861b-33727bba7db5",
  "decisionId": "83bca590-22a8-4e23-b907-cd2419b6977e",
  "journeyKey": "withdrawal-screening",
  "journeyVersion": 1,
  "flagged": true,
  "matches": [
    {
      "ruleKey": "high-amount",
      "ruleVersion": 1,
      "reason": "Amount meets the ZAR 10000.00 threshold"
    }
  ]
}
```

`eventId` links the decision to the input. `decisionId` identifies the stored execution. The journey and rule versions explain which definitions ran. A flag calls for review. A completed result with `flagged: false` means the active rules found no match.

Delivery can repeat. Downstream consumers deduplicate by the stable AMQP message ID carried in the message properties. The REST lookup serves a richer investigation record with status, shadow results, and stage evidence. An active execution that fails has a failed status in Investigate and no completed outcome on the decision route.

## Account tier routing

The tier catalogue stores a code and description for each tier. The same tier can be used on a personal or business account. In a bank integration the account reference, type, and tier come from authoritative account records. The demo accepts synthetic account values.

| Journey | Applicable tiers |
| --- | --- |
| Everyday withdrawals | `BRONZE`, `STUDENT`, `BROWN`, `WHITE` |
| Platinum withdrawals | `PLATINUM` |
| Default deposit or withdrawal | The transaction category has no audience override for the supplied tier. |

A journey audience selects a transaction category and up to eight tiers. The database prevents overlapping assignments for the same category and tier. The matching tier audience takes precedence over the category default. A conflicting edit returns HTTP 409 and leaves the original assignments intact. Edit the audience and run its regression catalogue again before promoting a shadow version. The running rule versions are pinned when each transaction is accepted.

Use Manage account tiers and New audience journey in Journeys to add a code with a description and assign it to a journey. A new audience starts from the active category default. This gives operators a starting point for publishing a shadow version and adding test cases for its own audience.

## Demo withdrawal behaviour

The **Sample account** picker contains three synthetic Bronze profiles. Each supplies a fixed typical ZAR withdrawal amount, a history count, and the snapshot date. The unusual-withdrawal rule uses a baseline dated before the event and flags when the amount reaches three times the typical amount with at least ten observations. For the same R2,500 event, the R300 account flags, the R3,500 account clears, and the limited-history account skips this check. The seeded Everyday shadow version includes the rule and all three comparison cases. Active journeys keep their existing rule versions.

## Proposed production baseline

For a behaviour rule, resolve a point-in-time baseline from prior transactions on that account, grouped by transaction category and currency. A withdrawal in ZAR should use the account's prior ZAR withdrawals. A baseline can record its snapshot ID, as-of time, window length, sample count, and amount statistics such as median and 95th percentile. Use observations available before the current transaction. Keep the snapshot reference and sample counts in the investigation result so that the decision can be explained and replayed.

The same R2,500 withdrawal can be unusual for an account that typically withdraws R300 and routine for one that typically withdraws R3,500. The comparison uses the account's observed activity. If history is insufficient, record that the behaviour rule could not evaluate and continue the other configured checks. A regression case for this rule should pin the account and baseline alongside the event and expected result.

For a versioned downstream contract, add a schema version, evaluation timestamp, and stable reason codes. Keep account details and the baseline itself in investigation evidence.

## Sample rules

The amount threshold and overnight withdrawal rules are joined by large deposit, low-value withdrawal, round amount, foreign currency, country mismatch, new device, gateway risk score, manual channel, cash deposit, and third-party beneficiary. These are synthetic demo settings. Published rule versions are immutable. Archived rules remain available to previously pinned journeys.

## Simulation and regression

| Workflow | Behavior |
| --- | --- |
| Simulate | Publishes a synthetic event through RabbitMQ, stores screening decisions, and follows the normal authoritative outcome path. |
| Regression catalogue | Evaluates saved cases using the same evaluator and stores comparison evidence separately from the live transaction flow. |

Create a case in Journeys or open a transaction in Investigate and choose **Use as test case**. Save its expected flag outcome, optional required rule match, and incident reference. The current shadow must pass every case before promotion. A new case or deployment change requires a new run.
