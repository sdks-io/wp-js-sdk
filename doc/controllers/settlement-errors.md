# Settlement Errors

```ts
const settlementErrorsApi = new SettlementErrorsApi(client);
```

## Class Name

`SettlementErrorsApi`

## Methods

* [Search Settlement Rejects](../../doc/controllers/settlement-errors.md#search-settlement-rejects)
* [Search Bank Card Rejects](../../doc/controllers/settlement-errors.md#search-bank-card-rejects)


# Search Settlement Rejects

Search settlement rejections.

```ts
async searchSettlementRejects(
  body: SettlementerrorsSettlementfileerrorsSearchRequest,
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SettlementerrorsSettlementfileerrorsSearchResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SettlementerrorsSettlementfileerrorsSearchRequest`](../../doc/models/settlementerrors-settlementfileerrors-search-request.md) | Body, Required | - |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SettlementerrorsSettlementfileerrorsSearchResponse`](../../doc/models/settlementerrors-settlementfileerrors-search-response.md).

## Example Usage

```ts
const body: SettlementerrorsSettlementfileerrorsSearchRequest = {
  hierarchy: {
    level: Level3.Chain,
    values: [
      'TSTC09'
    ],
  },
  dateRange: {
    fromDate: '2025-10-22',
    toDate: '2025-10-22',
  },
};

try {
  const response = await settlementErrorsApi.searchSettlementRejects(body);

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
    if (error instanceof SettlementerrorsSettlementfileerrorsSearch0Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`SettlementerrorsSettlementfileerrorsSearch0Error`](../../doc/models/settlementerrors-settlementfileerrors-search-0-error.md) |


# Search Bank Card Rejects

Search bank card rejections.

```ts
async searchBankCardRejects(
  body: SettlementerrorsPendingsettlementbatchesSearchRequest,
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<
ApiResponse<SettlementerrorsPendingsettlementbatchesSearchResponse>
>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SettlementerrorsPendingsettlementbatchesSearchRequest`](../../doc/models/settlementerrors-pendingsettlementbatches-search-request.md) | Body, Required | - |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SettlementerrorsPendingsettlementbatchesSearchResponse`](../../doc/models/settlementerrors-pendingsettlementbatches-search-response.md).

## Example Usage

```ts
const body: SettlementerrorsPendingsettlementbatchesSearchRequest = {
  hierarchy: {
    level: Level3.Chain,
    values: [
      'TSTC09'
    ],
  },
  dateRange: {
    fromDate: '2025-04-09',
    toDate: '2025-04-09',
  },
};

try {
  const response = await settlementErrorsApi.searchBankCardRejects(body);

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
    if (error instanceof SettlementerrorsPendingsettlementbatchesSearch0Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`SettlementerrorsPendingsettlementbatchesSearch0Error`](../../doc/models/settlementerrors-pendingsettlementbatches-search-0-error.md) |

