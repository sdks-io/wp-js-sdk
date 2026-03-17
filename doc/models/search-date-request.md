
# Search Date Request

*This model accepts additional fields of type unknown.*

## Structure

`SearchDateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination \| undefined`](../../doc/models/pagination.md) | Optional | - |
| `hierarchy` | [`Hierarchy2`](../../doc/models/hierarchy-2.md) | Required | - |
| `dateRange` | [`DateRange1`](../../doc/models/date-range-1.md) | Required | - |
| `batchCardType` | [`BatchCardType1 \| undefined`](../../doc/models/batch-card-type-1.md) | Optional | - |
| `sortResultsBy` | [`SortResultsBy3 \| undefined`](../../doc/models/sort-results-by-3.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "hierarchy": {
    "level": "MERCHANT",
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
  "pagination": {
    "pageNumber": 16776215,
    "pageSize": 1000,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "batchCardType": "CREDIT",
  "sortResultsBy": {
    "fieldName": "PROCESS_DATE",
    "orderBy": "ASC",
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

