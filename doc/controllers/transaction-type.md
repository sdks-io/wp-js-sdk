# Transaction Type

```ts
const transactionTypeApi = new TransactionTypeApi(client);
```

## Class Name

`TransactionTypeApi`


# Get Transaction Type

The specific nature or purpose of a financial activity, such as purchases, withdrawals, or transfers.

```ts
async getTransactionType(
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionTypeCode[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionTypeCode[]`](../../doc/models/transaction-type-code.md).

## Example Usage

```ts
const vCorrelationId = '24578e35-9bd2-238f-b4c2-0bc9ad9aed2b';

try {
  const response = await transactionTypeApi.getTransactionType(vCorrelationId);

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
    if (error instanceof TransactionTypes0Error) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
[
  {
    "code": "GAX",
    "shortDescription": "Actvn Revsl    ",
    "longDescription": "Activation Reversal"
  },
  {
    "code": "253",
    "shortDescription": "SALE",
    "longDescription": "SALE"
  },
  {
    "code": "49",
    "shortDescription": "INTERBANK CR",
    "longDescription": "INTERBANK TRANSFER CREDIT"
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`TransactionTypes0Error`](../../doc/models/transaction-types-0-error.md) |

