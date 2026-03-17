
# Settlementerrors Settlementfileerrors Search Response

*This model accepts additional fields of type unknown.*

## Structure

`SettlementerrorsSettlementfileerrorsSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination4 \| undefined`](../../doc/models/pagination-4.md) | Optional | - |
| `details` | [`SettlementRejRealTimeTransaction[] \| undefined`](../../doc/models/settlement-rej-real-time-transaction.md) | Optional | The settlement rejection details.<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "pagination": {
    "pageNumber": 16776215,
    "pageSize": 1000,
    "totalRowCount": 8999,
    "totalReturnedCount": 1000,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "details": [
    {
      "processedDate": "2016-03-13T12:52:32.123Z",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "resubmitDate": "2016-03-13T12:52:32.123Z",
      "accountNumber": "accountNumber8",
      "ddaNumber": "ddaNumber8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "processedDate": "2016-03-13T12:52:32.123Z",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "resubmitDate": "2016-03-13T12:52:32.123Z",
      "accountNumber": "accountNumber8",
      "ddaNumber": "ddaNumber8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "processedDate": "2016-03-13T12:52:32.123Z",
      "transactionDate": "2016-03-13T12:52:32.123Z",
      "resubmitDate": "2016-03-13T12:52:32.123Z",
      "accountNumber": "accountNumber8",
      "ddaNumber": "ddaNumber8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

