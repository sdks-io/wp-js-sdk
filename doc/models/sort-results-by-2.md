
# Sort Results by 2

*This model accepts additional fields of type unknown.*

## Structure

`SortResultsBy2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | [`FieldName2 \| undefined`](../../doc/models/field-name-2.md) | Optional | - |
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

