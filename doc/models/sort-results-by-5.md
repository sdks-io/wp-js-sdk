
# Sort Results by 5

*This model accepts additional fields of type unknown.*

## Structure

`SortResultsBy5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | [`FieldName5 \| undefined`](../../doc/models/field-name-5.md) | Optional | - |
| `orderBy` | [`OrderBy \| undefined`](../../doc/models/order-by.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fieldName": "CHAIN_CODE",
  "orderBy": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

