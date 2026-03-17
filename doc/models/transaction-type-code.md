
# Transaction Type Code

The codes for the type of transactions.

*This model accepts additional fields of type unknown.*

## Structure

`TransactionTypeCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | The code of the transaction type.<br><br>**Constraints**: *Maximum Length*: `3` |
| `shortDescription` | `string \| undefined` | Optional | The short description of the transaction type.<br><br>**Constraints**: *Maximum Length*: `255` |
| `longDescription` | `string \| undefined` | Optional | The long description of the transaction type.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": "GAX",
  "shortDescription": "Actvn Revsl",
  "longDescription": "Activation Reversal",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

