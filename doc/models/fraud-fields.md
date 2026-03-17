
# Fraud Fields

Metric indicating a transaction's potential fraudulent activity level.

*This model accepts additional fields of type unknown.*

## Structure

`FraudFields`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fraudScore` | [`FraudScore \| undefined`](../../doc/models/fraud-score.md) | Optional | - |
| `fraudResponseCode` | [`FraudResponseCode \| undefined`](../../doc/models/fraud-response-code.md) | Optional | **Constraints**: *Maximum Length*: `256` |
| `fraudRuleResult` | [`FraudRuleResult \| undefined`](../../doc/models/fraud-rule-result.md) | Optional | **Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fraudScore": {
    "fromScore": 1.0,
    "toScore": 1.0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "fraudResponseCode": "NO_RESPONSE_FRAUD_SYSTEM_ERROR",
  "fraudRuleResult": "DECLINE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

