
# Payment Gateway Details

The details of the payment gateway.

*This model accepts additional fields of type unknown.*

## Structure

`PaymentGatewayDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `posApplicationId` | `string \| undefined` | Optional | The unique identifier for a point-of-sale application used in transactions.<br><br>**Constraints**: *Maximum Length*: `6` |
| `posApplicationName` | `string \| undefined` | Optional | The name given to a point-of-sale system.<br><br>**Constraints**: *Maximum Length*: `50` |
| `posApplicationVersion` | `string \| undefined` | Optional | The specific version of the point-of-sale software.<br><br>**Constraints**: *Maximum Length*: `50` |
| `gatewayTransactionId` | `string \| undefined` | Optional | The unique identifier for quick and efficient tracking and processing of a transaction.<br><br>**Constraints**: *Maximum Length*: `20` |
| `paymentReferenceNumber` | `unknown \| undefined` | Optional | Payment Account Reference (PAR) number is a unique identifier assigned to a cardholder’s payment account. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "posApplicationId": "1111",
  "posApplicationName": "Express 1",
  "posApplicationVersion": "Express.2.39.0",
  "gatewayTransactionId": "9598394756",
  "paymentReferenceNumber": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

