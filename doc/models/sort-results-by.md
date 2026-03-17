
# Sort Results By

*This model accepts additional fields of type unknown.*

## Structure

`SortResultsBy`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | [`FieldName \| undefined`](../../doc/models/field-name.md) | Optional | **Constraints**: *Maximum Length*: `21` |
| `orderBy` | [`OrderBy \| undefined`](../../doc/models/order-by.md) | Optional | **Constraints**: *Maximum Length*: `4` |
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

