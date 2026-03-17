# Settlements

Endpoint to retrieve the settled transaction details for a given hierarchy and date range with a 45-day limit and unrestricted lookup period. Optional fields help refine the search.

```ts
const settlementsApi = new SettlementsApi(client);
```

## Class Name

`SettlementsApi`


# Search Settlements

Endpoint to retrieve the settled transaction details for a given hierarchy and date range, with a 45-day limit and unrestricted lookup period. Optional fields help refine the search.

```ts
async searchSettlements(
  body: SettlementsSearchRequest,
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SettlementsSearchResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SettlementsSearchRequest`](../../doc/models/settlements-search-request.md) | Body, Required | - |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SettlementsSearchResponse`](../../doc/models/settlements-search-response.md).

## Example Usage

```ts
const body: SettlementsSearchRequest = {
  hierarchy: {
    level: Level.Chain,
    values: [
      'TSTC04',
      'TSTC05',
      'TSTC06',
      'TSTC07',
      'TSTC08',
      'TSTC09'
    ],
  },
  dateRange: {
    fromDate: '2024-03-10',
    toDate: '2024-04-09',
  },
};

try {
  const response = await settlementsApi.searchSettlements(body);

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
    if (error instanceof SettlementsSearch0Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`SettlementsSearch0Error`](../../doc/models/settlements-search-0-error.md) |

