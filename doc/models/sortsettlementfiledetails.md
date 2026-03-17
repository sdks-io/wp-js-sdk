
# Sortsettlementfiledetails

Used for sorting results.

*This model accepts additional fields of type unknown.*

## Structure

`Sortsettlementfiledetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | [`FieldName4 \| undefined`](../../doc/models/field-name-4.md) | Optional | - |
| `orderBy` | [`OrderBy \| undefined`](../../doc/models/order-by.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fieldName": "PROCESS_DATE",
  "orderBy": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

