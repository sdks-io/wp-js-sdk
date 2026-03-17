
# Signifyd Detail

Provides information on the signify details.

*This model accepts additional fields of type unknown.*

## Structure

`SignifydDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fraudVendorId` | `string \| undefined` | Optional | An vendor identification used in fraudulent schemes to deceive and exploit unsuspecting individuals or organizations.<br><br>**Constraints**: *Maximum Length*: `22` |
| `fraudCoverageType` | [`FraudCoverageType \| undefined`](../../doc/models/fraud-coverage-type.md) | Optional | - |
| `fraudDetectionStage` | [`FraudDetectionStage \| undefined`](../../doc/models/fraud-detection-stage.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fraudVendorId": "34455",
  "fraudCoverageType": {
    "code": "code2",
    "shortDescription": "shortDescription0",
    "longDescription": "longDescription4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "fraudDetectionStage": {
    "code": "code8",
    "shortDescription": "shortDescription6",
    "longDescription": "longDescription0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

