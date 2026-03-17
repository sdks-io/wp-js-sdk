# Transaction Status

```ts
const transactionStatusApi = new TransactionStatusApi(client);
```

## Class Name

`TransactionStatusApi`


# Get Transaction Status

Indicates the current state of a financial transaction, whether it's pending, completed, failed, or under review.

```ts
async getTransactionStatus(
  vCorrelationId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionStatusCode[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vCorrelationId` | `string \| undefined` | Header, Optional | Correlation Id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionStatusCode[]`](../../doc/models/transaction-status-code.md).

## Example Usage

```ts
const vCorrelationId = '24578e35-9bd2-238f-b4c2-0bc9ad9aed2b';

try {
  const response = await transactionStatusApi.getTransactionStatus(vCorrelationId);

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
    if (error instanceof TransactionStatuses0Error) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
[
  {
    "code": "AA",
    "shortDescription": "APPROVAL",
    "longDescription": "APPROVAL"
  },
  {
    "code": "AB",
    "shortDescription": "APPRVL FOR LESS",
    "longDescription": "APPROVAL FOR LESSER AMOUNT (GIFT CARD)"
  },
  {
    "code": "014",
    "shortDescription": "NO FROM ACCT",
    "longDescription": "NO FROM ACCT"
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Default errors | [`TransactionStatuses0Error`](../../doc/models/transaction-statuses-0-error.md) |

