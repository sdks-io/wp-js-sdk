# Settlement Daily Totals

```ts
const settlementDailyTotalsApi = new SettlementDailyTotalsApi(client);
```

## Class Name

`SettlementDailyTotalsApi`


# Search Settlements Daily Totals

Retrieve the settled transactions daily financial activity for a given hierarchy and date range. Optional fields help refine the search.

```ts
async searchSettlementsDailyTotals(
  body: SettlementsDailyTotalsSearchRequest,
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SettlementsDailyTotalsSearchResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SettlementsDailyTotalsSearchRequest`](../../doc/models/settlements-daily-totals-search-request.md) | Body, Required | - |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SettlementsDailyTotalsSearchResponse`](../../doc/models/settlements-daily-totals-search-response.md).

## Example Usage

```ts
const body: SettlementsDailyTotalsSearchRequest = {
  hierarchy: {
    level: Level1.Chain,
    values: [
      'TSTC09'
    ],
  },
  dateType: DateType.ProcessDate,
  dateRange: {
    fromDate: '2025-10-06',
    toDate: '2025-10-06',
  },
};

try {
  const response = await settlementDailyTotalsApi.searchSettlementsDailyTotals(body);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof SettlementsDailyTotalsSearch0Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`SettlementsDailyTotalsSearch0Error`](../../doc/models/settlements-daily-totals-search-0-error.md) |

