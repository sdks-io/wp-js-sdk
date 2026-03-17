
# Credit Interchange Details

Provides information on interchange related details.

*This model accepts additional fields of type unknown.*

## Structure

`CreditInterchangeDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cardProductResults` | [`CardProductResults \| undefined`](../../doc/models/card-product-results.md) | Optional | - |
| `cardProductType` | [`CardProductType \| undefined`](../../doc/models/card-product-type.md) | Optional | - |
| `daysLate` | `string \| undefined` | Optional | The number of days late.<br><br>**Constraints**: *Maximum Length*: `3` |
| `discountAmount` | `string \| undefined` | Optional | The amount of the discount applied.<br><br>**Constraints**: *Maximum Length*: `255` |
| `interchangeCode` | [`InterchangeCode \| undefined`](../../doc/models/interchange-code.md) | Optional | - |
| `interchangeFee` | `string \| undefined` | Optional | Fees between banks for processing credit and debit transactions interchangeably.<br><br>**Constraints**: *Maximum Length*: `255` |
| `originalInterchangeIndicator` | `string \| undefined` | Optional | Indicator of organization interchange.<br><br>**Constraints**: *Maximum Length*: `1` |
| `surchargeAmount` | `string \| undefined` | Optional | The additional fee added to the original cost or payment.<br><br>**Constraints**: *Maximum Length*: `255` |
| `surchargeReason` | [`SurchargeReason \| undefined`](../../doc/models/surcharge-reason.md) | Optional | - |
| `merchantSurchargeAmount` | `string \| undefined` | Optional | The additional fee imposed by a merchant for using a particular payment method or service.<br><br>**Constraints**: *Maximum Length*: `255` |
| `convenienceFee` | `string \| undefined` | Optional | The charge for the convenience of using a service or making a transaction, typically online.<br><br>**Constraints**: *Maximum Length*: `255` |
| `billingIndicator` | [`BillingIndicator \| undefined`](../../doc/models/billing-indicator.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "daysLate": "02",
  "interchangeFee": "17.25",
  "originalInterchangeIndicator": "5",
  "surchargeAmount": "893.56",
  "merchantSurchargeAmount": "893.56",
  "convenienceFee": "12.25",
  "cardProductResults": {
    "code": "code8",
    "shortDescription": "shortDescription4",
    "longDescription": "longDescription0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "cardProductType": {
    "code": "code0",
    "shortDescription": "shortDescription2",
    "longDescription": "longDescription2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "discountAmount": "discountAmount0",
  "interchangeCode": {
    "code": "code2",
    "description": "description4",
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

