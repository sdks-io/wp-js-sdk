
# Fraud Sight Details

Provides information on the Fraudsight details.

*This model accepts additional fields of type unknown.*

## Structure

`FraudSightDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fraudScore` | `number \| undefined` | Optional | The measure that helps gauge risk involved with orders before processing.<br><br>**Constraints**: `>= 0`, `<= 1` |
| `fraudRule` | `string \| undefined` | Optional | The condition that helps you decide whether an activity is fraudulent or not.<br><br>**Constraints**: *Maximum Length*: `30` |
| `fraudResponseCode` | [`FraudResponseCode2 \| undefined`](../../doc/models/fraud-response-code-2.md) | Optional | - |
| `fraudRuleResult` | [`FraudRuleResult2 \| undefined`](../../doc/models/fraud-rule-result-2.md) | Optional | - |
| `fraudResponseTime` | `string \| undefined` | Optional | The time taken to verify if the transaction was fraudulent.<br><br>**Constraints**: *Maximum Length*: `4`, *Pattern*: `[0-9]{4}` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fraudScore": 0.13,
  "fraudRule": "CaR",
  "fraudResponseCode": {
    "code": "code6",
    "shortDescription": "shortDescription4",
    "longDescription": "longDescription8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "fraudRuleResult": {
    "code": "code2",
    "shortDescription": "shortDescription0",
    "longDescription": "longDescription4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "fraudResponseTime": "fraudResponseTime2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

