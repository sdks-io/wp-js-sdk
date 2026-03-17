
# Search Daily Totals Details

Fields used to search daily totals.

*This model accepts additional fields of type unknown.*

## Structure

`SearchDailyTotalsDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cardType` | `string \| undefined` | Optional | The category or classification of a payment card based on the issuing network.<br><br>**Constraints**: *Maximum Length*: `6` |
| `batchNumber` | `number \| undefined` | Optional | The 11-byte unique identifier assigned to a group of transactions that were handled together as a single unit.<br><br>**Constraints**: `<= 11` |
| `processDate` | `string \| undefined` | Optional | The date when the transaction has been processed for settlement between the two parties. |
| `transactionDate` | `string \| undefined` | Optional | The date and time when the bank has settled the transaction (deposits or withdraws funds). |
| `hierarchy` | [`Hierarchy10 \| undefined`](../../doc/models/hierarchy-10.md) | Optional | - |
| `transactionSummary` | [`TransactionSummary \| undefined`](../../doc/models/transaction-summary.md) | Optional | - |
| `interchangeDetails` | [`InterchangeDetails1 \| undefined`](../../doc/models/interchange-details-1.md) | Optional | - |
| `terminal` | [`Terminal \| undefined`](../../doc/models/terminal.md) | Optional | - |
| `fundedNetSettle` | [`FundedNetSettle2 \| undefined`](../../doc/models/funded-net-settle-2.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "cardType": "CREDIT",
  "processDate": "2022-07-19",
  "transactionDate": "2023-07-19",
  "batchNumber": 11,
  "hierarchy": {
    "chainCode": "chainCode0",
    "divisionNumber": "divisionNumber4",
    "storeNumber": "storeNumber2",
    "merchantId": "merchantId0",
    "alternateMerchantId": "alternateMerchantId0",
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

