
# Card Details

The details of card used for the transaction.

*This model accepts additional fields of type unknown.*

## Structure

`CardDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cardNumber` | `string \| undefined` | Optional | The number found on the card used to make a purchase, also referred to as the bank or credit card number. <br>Searches can be done on the full card number, on the first six and last four digits, or on the last four digits."<br><br>**Constraints**: *Maximum Length*: `19` |
| `cardType` | `string \| undefined` | Optional | The category or classification of a payment card based on the issuing network. <br> Possible values are CREDIT, DEBIT, and GIFT.<br><br>**Constraints**: *Maximum Length*: `6` |
| `expirationDate` | `string \| undefined` | Optional | The set time when a card will need to be replaced. |
| `cardNetwork` | [`CardNetwork \| undefined`](../../doc/models/card-network.md) | Optional | - |
| `cvv2ResponseCode` | [`Cvv2ResponseCode \| undefined`](../../doc/models/cvv-2-response-code.md) | Optional | - |
| `cvv2PresenceIndicator` | [`Cvv2PresenceIndicator \| undefined`](../../doc/models/cvv-2-presence-indicator.md) | Optional | - |
| `token` | `string \| undefined` | Optional | The numeric value that is the same length as the card number and is used as a substitution with proxy data. Max length of the token is 19 characters.<br><br>**Constraints**: *Maximum Length*: `19` |
| `tokenId` | `string \| undefined` | Optional | The host-generated numeric value created during the tokenization process using a token key assigned to a merchant. This value is returned to the point-of-sale when tokenization is requested along with the token for utilization.<br><br>**Constraints**: *Maximum Length*: `6` |
| `tokenAssuranceLevel` | `string \| undefined` | Optional | A request and response field. The score or confidence level that determines the expected level of assurance associated with the approved token requestor and the identification and verification method performed at the time of token request.<br><br>**Constraints**: *Maximum Length*: `2` |
| `tokenExpirationDate` | `string \| undefined` | Optional | The expiration date of the token in the YYYY-MM format with a fixed length of 6. |
| `internationalIndicator` | [`InternationalIndicator \| undefined`](../../doc/models/international-indicator.md) | Optional | - |
| `networkRejectIndicator` | `boolean \| undefined` | Optional | Possible values are true and false. |
| `networkPaymentTokenNumber` | `string \| undefined` | Optional | Indentifier for digital payment transactions.<br><br>**Constraints**: *Maximum Length*: `20` |
| `cardAccountTerm` | [`CardAccountTerm \| undefined`](../../doc/models/card-account-term.md) | Optional | - |
| `cardholderBankAcro` | `string \| undefined` | Optional | The acronym for the primary user of a payment card.<br><br>**Constraints**: *Maximum Length*: `4` |
| `tokenRequestorId` | `string \| undefined` | Optional | The unique identifier used to request network tokens from the card networks.<br><br>**Constraints**: *Maximum Length*: `11` |
| `bankNetDate` | `string \| undefined` | Optional | The payments network operated by Mastercard. The value is present only if the transaction is Mastercard, otherwise it's null. |
| `bankNetReferenceNumber` | `string \| undefined` | Optional | The unique identifier for transactions processed through banknet systems.<br><br>**Constraints**: *Maximum Length*: `9` |
| `marketSpecificDataIndicator` | [`MarketSpecificDataIndicator \| undefined`](../../doc/models/market-specific-data-indicator.md) | Optional | - |
| `dccMcpIndicator` | `string \| undefined` | Optional | Provides dynamic currency conversion information to the merchant. Applicable for credit (master credit card).<br><br>**Constraints**: *Maximum Length*: `1` |
| `lastFourOfPan` | `string \| undefined` | Optional | The last four digits of the PAN on the receipt.<br><br>**Constraints**: *Maximum Length*: `4` |
| `visaReversed` | `boolean \| undefined` | Optional | Indicates funds without corresponding transaction records in accounts. Possible values are true or false. |
| `visaReversedDate` | `string \| undefined` | Optional | The Visa transaction's reversed authorization date. |
| `mastercardWalletId` | `string \| undefined` | Optional | The Mastercard wallet identifier.<br><br>**Constraints**: *Maximum Length*: `3` |
| `mastercardTicIndicator` | [`MastercardTicIndicator \| undefined`](../../doc/models/mastercard-tic-indicator.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "cardNumber": "123456XXXXXX9876",
  "cardType": "CREDIT",
  "token": "374245111181117",
  "tokenId": "A834GD",
  "tokenAssuranceLevel": "99",
  "networkRejectIndicator": true,
  "networkPaymentTokenNumber": "CD",
  "cardholderBankAcro": "MAE1",
  "tokenRequestorId": "AZDAJAKAYHE",
  "dccMcpIndicator": "Y",
  "lastFourOfPAN": "3245",
  "visaReversed": false,
  "visaReversedDate": "2022-06-16",
  "mastercardWalletId": "DR1",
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
}
```

