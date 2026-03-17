
# Order by for Settled Daily Totals

The fields for sorting the settled daily totals.

*This model accepts additional fields of type unknown.*

## Structure

`OrderByForSettledDailyTotals`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | [`FieldName1 \| undefined`](../../doc/models/field-name-1.md) | Optional | **Constraints**: *Maximum Length*: `21` |
| `orderBy` | [`OrderBy \| undefined`](../../doc/models/order-by.md) | Optional | **Constraints**: *Maximum Length*: `4` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fieldName": "SALES_COUNT",
  "orderBy": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

