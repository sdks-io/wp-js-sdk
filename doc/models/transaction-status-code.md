
# Transaction Status Code

The statuses for the type of transactions.

*This model accepts additional fields of type unknown.*

## Structure

`TransactionStatusCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | The code of the transaction status.<br><br>**Constraints**: *Maximum Length*: `3` |
| `shortDescription` | `string \| undefined` | Optional | The short description of the transaction status.<br><br>**Constraints**: *Maximum Length*: `255` |
| `longDescription` | `string \| undefined` | Optional | The long description of the transaction status.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": "AB",
  "shortDescription": "APPRVL FOR LESS",
  "longDescription": "APPROVAL FOR LESSER AMOUNT (GIFT CARD)",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

