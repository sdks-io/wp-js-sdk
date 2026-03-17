
# Settlementerrors Pendingsettlementbatches Search 0 Error

*This model accepts additional fields of type unknown.*

## Structure

`SettlementerrorsPendingsettlementbatchesSearch0Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errorCode` | `string \| undefined` | Optional | Code of error<br><br>**Constraints**: *Maximum Length*: `256` |
| `errorMessage` | `string \| undefined` | Optional | Error Message<br><br>**Constraints**: *Maximum Length*: `256` |
| `target` | `string \| undefined` | Optional | Error Target<br><br>**Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "errorCode": "ERROR_CODE",
  "errorMessage": "Error message here.",
  "target": "Target field name.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

