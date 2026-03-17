
# Settlement Rej Real Time Transaction

The details of the real-time transactions settlement rejections.

*This model accepts additional fields of type unknown.*

## Structure

`SettlementRejRealTimeTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processedDate` | `string \| undefined` | Optional | The date when the transaction has been processed for settlement between the two parties. |
| `transactionDate` | `string \| undefined` | Optional | The date and time when the bank has settled/rejected the transaction (deposits or withdraws funds). |
| `resubmitDate` | `string \| undefined` | Optional | The resubmission date of the transaction. |
| `accountNumber` | `string \| undefined` | Optional | The account number or card number involved in the rejected transaction.<br><br>**Constraints**: *Maximum Length*: `19` |
| `ddaNumber` | `string \| undefined` | Optional | Demand deposit account is a type of bank account that offers access to money.<br><br>**Constraints**: *Maximum Length*: `17` |
| `amount` | `number \| undefined` | Optional | The rejected transaction amount.<br><br>**Constraints**: `<= 10` |
| `rejectionReason` | [`RejectionReason \| undefined`](../../doc/models/rejection-reason.md) | Optional | - |
| `hierarchy` | [`Hierarchy7 \| undefined`](../../doc/models/hierarchy-7.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "processedDate": "2022-07-19",
  "transactionDate": "2022-07-19",
  "resubmitDate": "2022-07-21",
  "accountNumber": "4445123456789012",
  "ddaNumber": "4020016689",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

