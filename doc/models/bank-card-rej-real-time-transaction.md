
# Bank Card Rej Real Time Transaction

The details of the real-time bank card transaction rejection.

*This model accepts additional fields of type unknown.*

## Structure

`BankCardRejRealTimeTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processDate` | `string \| undefined` | Optional | The date when the transaction has been processed for settlement between the two parties. |
| `batchNumber` | `number \| undefined` | Optional | The unique identifier assigned to a group of transactions that were handled together as a single unit.<br><br>**Constraints**: `<= 6` |
| `batchAmount` | `number \| undefined` | Optional | The total amount of all the transactions that are part of the batch file.<br><br>**Constraints**: `<= 10` |
| `saleCount` | `number \| undefined` | Optional | The sale count of the transaction.<br><br>**Constraints**: `<= 9999999999` |
| `saleAmount` | `number \| undefined` | Optional | The sale amount of the transaction.<br><br>**Constraints**: `>= 0`, `<= 9999999.99` |
| `returnCount` | `number \| undefined` | Optional | The number of items sent back from a transaction.<br><br>**Constraints**: `<= 9999999999` |
| `returnAmount` | `number \| undefined` | Optional | The amount returned from a transaction.<br><br>**Constraints**: `>= 0`, `<= 9999999.99` |
| `rejectionReason` | [`RejectionReason \| undefined`](../../doc/models/rejection-reason.md) | Optional | - |
| `batchHoldStatus` | [`BatchHoldStatus \| undefined`](../../doc/models/batch-hold-status.md) | Optional | - |
| `hierarchy` | [`Hierarchy9 \| undefined`](../../doc/models/hierarchy-9.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "processDate": "2021-07-19",
  "saleCount": 7,
  "saleAmount": 37551.08,
  "returnCount": 2,
  "returnAmount": 113.08,
  "batchNumber": 6,
  "batchAmount": 10.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

