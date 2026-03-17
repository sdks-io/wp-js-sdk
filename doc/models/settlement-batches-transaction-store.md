
# Settlement Batches Transaction Store

Request fields for settlement batches for a store.

*This model accepts additional fields of type unknown.*

## Structure

`SettlementBatchesTransactionStore`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hierarchy` | [`Hierarchy4 \| undefined`](../../doc/models/hierarchy-4.md) | Optional | - |
| `processDate` | `string \| undefined` | Optional | The date when the transaction has been processed for settlement between the two parties. |
| `numberOfBatches` | `number \| undefined` | Optional | Refers to a group of processed transaction records. |
| `batchCardType` | `string \| undefined` | Optional | The category or classification of a payment card based on the issuing network. Types are CREDIT,DEBIT, and EBT.<br><br>**Constraints**: *Maximum Length*: `6` |
| `saleCount` | `number \| undefined` | Optional | Indicates the number of items sold within a specific batch quantity.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `saleAmount` | `number \| undefined` | Optional | Total revenue generated from selling items within a specific batch.<br><br>**Constraints**: `>= 0`, `<= 99999999.99` |
| `returnCount` | `number \| undefined` | Optional | Indicates the number of items sent back within a batch.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `returnAmount` | `number \| undefined` | Optional | Indicates amount refunded within a batch.<br><br>**Constraints**: `>= 0`, `<= 999999999.99` |
| `cashAdvanceCount` | `number \| undefined` | Optional | The total number of cash advances that were issued.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `cashAdvanceAmount` | `number \| undefined` | Optional | The sum of the borrowed funds.<br><br>**Constraints**: `>= 0`, `<= 99999999.99` |
| `netCount` | `number \| undefined` | Optional | The total remaining amount after deductions.<br><br>**Constraints**: `>= 0`, `<= 999999999` |
| `netAmount` | `number \| undefined` | Optional | The count minus deductions.<br><br>**Constraints**: `>= 0`, `<= 99999999.99` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "processDate": "2023-07-19",
  "numberOfBatches": 125,
  "batchCardType": "CREDIT",
  "saleCount": 2458.0,
  "saleAmount": 37551.08,
  "returnCount": 6589,
  "returnAmount": 113.08,
  "cashAdvanceCount": 548,
  "cashAdvanceAmount": 199.51,
  "netCount": 1845,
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

