
# Search Daily Totals

Provides the details of the all the card transactions grouped by card type, batch number, and process date."

*This model accepts additional fields of type unknown.*

## Structure

`SearchDailyTotals`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`PaginationResponse \| undefined`](../../doc/models/pagination-response.md) | Optional | The format used to display your resources. |
| `details` | [`SearchDailyTotalsDetails[] \| undefined`](../../doc/models/search-daily-totals-details.md) | Optional | Retrieves the daily total information.<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `1` |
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
      "cardType": "cardType4",
      "batchNumber": 11,
      "processDate": "2016-03-13T12:52:32.123Z",
      "transactionDate": "2016-03-13T12:52:32.123Z",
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
    },
    {
      "cardType": "cardType4",
      "batchNumber": 11,
      "processDate": "2016-03-13T12:52:32.123Z",
      "transactionDate": "2016-03-13T12:52:32.123Z",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

