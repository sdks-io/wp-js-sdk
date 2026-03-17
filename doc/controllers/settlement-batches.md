# Settlement Batches

```ts
const settlementBatchesApi = new SettlementBatchesApi(client);
```

## Class Name

`SettlementBatchesApi`

## Methods

* [Search Settlement Batches Store](../../doc/controllers/settlement-batches.md#search-settlement-batches-store)
* [Search Settlement Batches Date](../../doc/controllers/settlement-batches.md#search-settlement-batches-date)


# Search Settlement Batches Store

Search settlement batches grouped by store.

```ts
async searchSettlementBatchesStore(
  body: SearchStoreRequest,
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SearchStoreResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchStoreRequest`](../../doc/models/search-store-request.md) | Body, Required | - |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SearchStoreResponse`](../../doc/models/search-store-response.md).

## Example Usage

```ts
const body: SearchStoreRequest = {
  hierarchy: {
    level: Level2.Chain,
    values: [
      'TSTC09'
    ],
  },
  dateRange: {
    fromDate: '2025-10-06',
    toDate: '2025-10-06',
  },
  additionalProperties: {
    'dateType': 'PROCESS_DATE'
  },
};

try {
  const response = await settlementBatchesApi.searchSettlementBatchesStore(body);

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
    if (error instanceof SearchStore0Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`SearchStore0Error`](../../doc/models/search-store-0-error.md) |


# Search Settlement Batches Date

Search settlement batches grouped by date.

```ts
async searchSettlementBatchesDate(
  body: SearchDateRequest,
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SearchDateResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchDateRequest`](../../doc/models/search-date-request.md) | Body, Required | - |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SearchDateResponse`](../../doc/models/search-date-response.md).

## Example Usage

```ts
const body: SearchDateRequest = {
  hierarchy: {
    level: Level2.Chain,
    values: [
      'TSTC09'
    ],
  },
  dateRange: {
    fromDate: '2025-10-06',
    toDate: '2025-10-06',
  },
  additionalProperties: {
    'dateType': 'PROCESS_DATE'
  },
};

try {
  const response = await settlementBatchesApi.searchSettlementBatchesDate(body);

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
    if (error instanceof SearchDate0Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`SearchDate0Error`](../../doc/models/search-date-0-error.md) |

