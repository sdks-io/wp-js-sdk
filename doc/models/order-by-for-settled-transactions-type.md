
# Order by for Settled Transactions Type

The fields for sorting the settled transactions type.

*This model accepts additional fields of type unknown.*

## Structure

`OrderByForSettledTransactionsType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | [`FieldName \| undefined`](../../doc/models/field-name.md) | Optional | **Constraints**: *Maximum Length*: `21` |
| `orderBy` | [`OrderBy \| undefined`](../../doc/models/order-by.md) | Optional | **Constraints**: *Maximum Length*: `4` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fieldName": "CARD_TYPE",
  "orderBy": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

