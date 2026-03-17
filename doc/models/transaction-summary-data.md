
# Transaction Summary Data

The summary of the transaction data.

*This model accepts additional fields of type unknown.*

## Structure

`TransactionSummaryData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `settlementAmount` | `number \| undefined` | Optional | The total sum of transactions processed and finalized within a specific time period.<br><br>**Constraints**: `>= 0`, `<= 999999999.99` |
| `authorizationAmount` | `number \| undefined` | Optional | The approved amount of money to be charged.<br><br>**Constraints**: `>= 0`, `<= 1E+17` |
| `discountAmount` | `number \| undefined` | Optional | The amount of the discount applied.<br><br>**Constraints**: `>= 0`, `<= 999999.999999999` |
| `salesCount` | `number \| undefined` | Optional | The number of card sales over a given period of time.<br><br>**Constraints**: `<= 999999999` |
| `returnsCount` | `number \| undefined` | Optional | The number of returns over a given period of time.<br><br>**Constraints**: `<= 999999999` |
| `transactionsCount` | `number \| undefined` | Optional | The number of transactions over a given period of time.<br><br>**Constraints**: `<= 999999999` |
| `reversalsCount` | `number \| undefined` | Optional | The number of reversals over a given period of time.<br><br>**Constraints**: `<= 999999999` |
| `adjustmentsCount` | `number \| undefined` | Optional | The number of corrections or changes made to finalized transactions.<br><br>**Constraints**: `<= 999999999` |
| `adjustmentsAmount` | `number \| undefined` | Optional | The amount of the transaction totals changed for accuracy and reconciliation purposes.<br><br>**Constraints**: `>= 0`, `<= 999999999.99` |
| `approvedAmount` | `number \| undefined` | Optional | The agreed upon sum for a transaction after authorization and processing steps.<br><br>**Constraints**: `>= 0`, `<= 999999999.99` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "settlementAmount": 100.04,
  "authorizationAmount": 150.87,
  "salesCount": 485.0,
  "returnsCount": 275.0,
  "transactionsCount": 548,
  "reversalsCount": 563,
  "adjustmentsCount": 3487,
  "adjustmentsAmount": 54.09,
  "approvedAmount": 29.04,
  "discountAmount": 226.18,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

