
# Settlement Batches Transaction Date

The settlement batches transaction date.

*This model accepts additional fields of type unknown.*

## Structure

`SettlementBatchesTransactionDate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hierarchy` | [`Hierarchy4 \| undefined`](../../doc/models/hierarchy-4.md) | Optional | - |
| `processDate` | `string \| undefined` | Optional | The date when the transaction has been processed for settlement between the two parties. |
| `batchNumber` | `number \| undefined` | Optional | The 11-byte unique identifier assigned to a group of transactions that were handled together as a single unit. |
| `batchCardType` | `string \| undefined` | Optional | The category or classification of a payment card based on the issuing network. The type is either Credit or Debit.<br><br>**Constraints**: *Maximum Length*: `6` |
| `saleCount` | `number \| undefined` | Optional | The number of items sold within a specific batch quantity.<br><br>**Constraints**: `>= 0`, `<= 9999999999` |
| `saleAmount` | `number \| undefined` | Optional | The total revenue generated from selling items within a specific batch.<br><br>**Constraints**: `>= 0`, `<= 9999999999999.99` |
| `returnCount` | `number \| undefined` | Optional | The number of items sent back within a batch.<br><br>**Constraints**: `>= 0`, `<= 9999` |
| `returnAmount` | `number \| undefined` | Optional | The amount refunded within a batch.<br><br>**Constraints**: `>= 0`, `<= 9999999999999.99` |
| `cashAdvanceCount` | `number \| undefined` | Optional | The total number of cash advances issued.<br><br>**Constraints**: `>= 0`, `<= 9999` |
| `cashAdvanceAmount` | `number \| undefined` | Optional | The sum of the borrowed funds.<br><br>**Constraints**: `>= 0`, `<= 9999999999999.99` |
| `netCount` | `number \| undefined` | Optional | The total remaining amount after deductions.<br><br>**Constraints**: `>= 0`, `<= 9999` |
| `netAmount` | `number \| undefined` | Optional | The count minus deductions.<br><br>**Constraints**: `>= 0`, `<= 9999999999999.99` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "processDate": "2023-07-19",
  "batchNumber": 311111,
  "batchCardType": "CREDIT",
  "saleCount": 7,
  "saleAmount": 37551.08,
  "returnCount": 2,
  "returnAmount": 113.08,
  "cashAdvanceCount": 2,
  "cashAdvanceAmount": 109.51,
  "netCount": 1,
  "netAmount": 77.52,
  "hierarchy": {
    "storeNumber": "storeNumber2",
    "merchantId": "merchantId0",
    "chainName": "chainName8",
    "merchantName": "merchantName4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

