
# Search Settle Transactions Request

The request fields to retrieve the search settle transactions.

*This model accepts additional fields of type unknown.*

## Structure

`SearchSettleTransactionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination \| undefined`](../../doc/models/pagination.md) | Optional | - |
| `sortResultsBy` | [`SortResultsBy \| undefined`](../../doc/models/sort-results-by.md) | Optional | - |
| `hierarchy` | [`Hierarchy`](../../doc/models/hierarchy.md) | Required | - |
| `dateType` | [`DateType \| undefined`](../../doc/models/date-type.md) | Optional | **Constraints**: *Maximum Length*: `16` |
| `dateRange` | [`DateRange1`](../../doc/models/date-range-1.md) | Required | - |
| `cardTypes` | [`CardTypes \| undefined`](../../doc/models/card-types.md) | Optional | **Constraints**: *Maximum Length*: `6` |
| `cardNetworks` | [`CardNetworks \| undefined`](../../doc/models/card-networks.md) | Optional | - |
| `cardNumber` | `string \| undefined` | Optional | The number found on the card used to make a purchase, also referred to as the bank or credit card number. Searches can be done on the full card number, on the first six and last four digits, on the first six digits, or on the last four digit.<br><br>**Constraints**: *Maximum Length*: `19` |
| `token` | `bigint \| undefined` | Optional | The numeric value that is the same length as the card number and is used as a substitution with proxy data. Max length of the token is 19 characters.<br><br>**Constraints**: `<= 19` |
| `referenceNumber` | `string \| undefined` | Optional | The key to uniquely identify a card transaction based on the ISO 8583 standard. <br> Card Type is mandatory for passing search by Reference Number.<br><br>**Constraints**: *Maximum Length*: `23` |
| `transactionId` | `string \| undefined` | Optional | The unique 12-19 digit identifier that is generated with every card transaction and from the electronic transfer of funds.<br><br>**Constraints**: *Maximum Length*: `19` |
| `transactionTypeCode` | [`TransactionTypeCode1 \| undefined`](../../doc/models/transaction-type-code-1.md) | Optional | **Constraints**: *Maximum Length*: `3` |
| `transactionStatusCode` | [`TransactionStatusCode1 \| undefined`](../../doc/models/transaction-status-code-1.md) | Optional | **Constraints**: *Maximum Length*: `3` |
| `transactionAmountRange` | [`TransactionAmountRange \| undefined`](../../doc/models/transaction-amount-range.md) | Optional | - |
| `fraudFields` | [`FraudFields2 \| undefined`](../../doc/models/fraud-fields-2.md) | Optional | - |
| `customerFields` | [`CustomerFields2 \| undefined`](../../doc/models/customer-fields-2.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "hierarchy": {
    "chainCode": "PA1234",
    "level": "DIVISION",
    "values": [
      "values6",
      "values7"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "dateRange": {
    "fromDate": "2021-12-01",
    "toDate": "2021-12-01",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "cardNumber": "123456XXXXXX9876",
  "referenceNumber": "2444677778440029",
  "transactionId": "141715459519",
  "pagination": {
    "pageNumber": 16776215,
    "pageSize": 1000,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "sortResultsBy": {
    "fieldName": "CHAIN_CODE",
    "orderBy": "ASC",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "dateType": "PROCESS_DATE",
  "cardTypes": "WIC",
  "cardNetworks": "COBRAND",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

