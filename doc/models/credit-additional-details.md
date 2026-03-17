
# Credit Additional Details

Provides additional details on the credit transaction.

*This model accepts additional fields of type unknown.*

## Structure

`CreditAdditionalDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hasAdjustmentRecords` | `string \| undefined` | Optional | Refers to any adjustment made in the records.<br><br>**Constraints**: *Maximum Length*: `1` |
| `forcePost` | `boolean \| undefined` | Optional | Possible values are True or False. |
| `airlineInvoiceNumber` | `string \| undefined` | Optional | Unique identifier for the airline invoice billing transactions.<br><br>**Constraints**: *Maximum Length*: `14` |
| `airlineTicketNumber` | `string \| undefined` | Optional | Unique identifier for the airline ticket billing transactions.<br><br>**Constraints**: *Maximum Length*: `25` |
| `airlineDepartureDate` | `string \| undefined` | Optional | The scheduled day a flight leaves. |
| `unmatchedCredit` | `boolean \| undefined` | Optional | Indicates funds without corresponding transaction records in the accounts. Possible values are true or false. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "forcePost": true,
  "airlineInvoiceNumber": "A12GB2314234G1",
  "airlineTicketNumber": "IN9854GBFDTA12GB2314234G1",
  "airlineDepartureDate": "2024-03-16",
  "unmatchedCredit": true,
  "hasAdjustmentRecords": "hasAdjustmentRecords2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

