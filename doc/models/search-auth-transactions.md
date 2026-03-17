
# Search Auth Transactions

Search authorization transaction information.

*This model accepts additional fields of type unknown.*

## Structure

`SearchAuthTransactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionDetails` | [`TransactionDetails2 \| undefined`](../../doc/models/transaction-details-2.md) | Optional | - |
| `cardDetails` | [`CardDetails2 \| undefined`](../../doc/models/card-details-2.md) | Optional | - |
| `locationDetails` | [`LocationDetails2 \| undefined`](../../doc/models/location-details-2.md) | Optional | - |
| `interchangeDetails` | [`InterchangeDetails \| undefined`](../../doc/models/interchange-details.md) | Optional | - |
| `premiumPayback` | [`PremiumPayback \| undefined`](../../doc/models/premium-payback.md) | Optional | - |
| `otherServices` | [`OtherServices2 \| undefined`](../../doc/models/other-services-2.md) | Optional | - |
| `emvDetails` | [`EmvDetails2 \| undefined`](../../doc/models/emv-details-2.md) | Optional | - |
| `fraudSightDetails` | [`FraudSightDetails2 \| undefined`](../../doc/models/fraud-sight-details-2.md) | Optional | - |
| `signifyDetails` | [`SignifyDetails \| undefined`](../../doc/models/signify-details.md) | Optional | - |
| `additionalDetails` | [`AdditionalDetails \| undefined`](../../doc/models/additional-details.md) | Optional | - |
| `customerFields` | [`CustomerFields2 \| undefined`](../../doc/models/customer-fields-2.md) | Optional | - |
| `paymentGatewayDetails` | [`PaymentGatewayDetails1 \| undefined`](../../doc/models/payment-gateway-details-1.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transactionDetails": {
    "transactionId": "transactionId4",
    "processDate": "2016-03-13T12:52:32.123Z",
    "transactionDateTime": "2016-03-13T12:52:32.123Z",
    "authorizationAmount": 190.72,
    "approvedAmount": 149.58,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "cardDetails": {
    "cardNumber": "cardNumber0",
    "cardType": "cardType8",
    "expirationDate": "2016-03-13T12:52:32.123Z",
    "cardNetwork": {
      "code": "code8",
      "shortDescription": "shortDescription6",
      "longDescription": "longDescription0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "cvv2ResponseCode": {
      "code": "code8",
      "shortDescription": "shortDescription4",
      "longDescription": "longDescription0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "locationDetails": {
    "hierarchy": {
      "chainCode": "chainCode0",
      "divisionNumber": "divisionNumber4",
      "storeNumber": "storeNumber2",
      "merchantId": "merchantId0",
      "alternateMerchantId": "alternateMerchantId0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "alternateMerchantId": "alternateMerchantId8",
    "alternateStoreNumber": "alternateStoreNumber0",
    "merchantName": "merchantName2",
    "acro": "acro2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "interchangeDetails": {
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
    "daysLate": "daysLate4",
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
  },
  "premiumPayback": {
    "indicatorPassed": false,
    "eligibleBIN": false,
    "eligible": false,
    "redemptionAccepted": false,
    "redemptionAmount": 78.86,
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

