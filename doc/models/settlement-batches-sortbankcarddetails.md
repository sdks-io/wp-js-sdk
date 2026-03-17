
# Settlement Batches Sortbankcarddetails

Used for sorting.

*This model accepts additional fields of type unknown.*

## Structure

`SettlementBatchesSortbankcarddetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | [`FieldName3 \| undefined`](../../doc/models/field-name-3.md) | Optional | - |
| `orderBy` | [`OrderBy \| undefined`](../../doc/models/order-by.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fieldName": "SALE_AMOUNT",
  "orderBy": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

