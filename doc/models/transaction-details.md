
# Transaction Details

Provides transaction amount related information.

*This model accepts additional fields of type unknown.*

## Structure

`TransactionDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionId` | `string \| undefined` | Optional | The unique 12-19 digit identifier that is generated with every card transaction and from the electronic transfer of funds.<br><br>**Constraints**: *Maximum Length*: `19` |
| `processDate` | `string \| undefined` | Optional | Refers to the date when the transaction has been processed for settlement between the two parties. |
| `transactionDateTime` | `string \| undefined` | Optional | Refers to the date and time when the bank has settled the transaction (deposits or withdraws funds). |
| `authorizationAmount` | `number \| undefined` | Optional | The approved amount of money to be charged.<br><br>**Constraints**: `>= 0`, `<= 99999999.99` |
| `approvedAmount` | `number \| undefined` | Optional | The agreed upon sum for a transaction after authorization and processing steps.<br><br>**Constraints**: `>= 0`, `<= 99999999.99` |
| `authorizationCode` | `string \| undefined` | Optional | The six number code from the issuing bank to the vendor that authorizes the sale.<br><br>**Constraints**: *Maximum Length*: `6` |
| `authorizationCurrency` | [`AuthorizationCurrency \| undefined`](../../doc/models/authorization-currency.md) | Optional | - |
| `authorizationSource` | [`AuthorizationSource \| undefined`](../../doc/models/authorization-source.md) | Optional | - |
| `transactionType` | [`TransactionType \| undefined`](../../doc/models/transaction-type.md) | Optional | - |
| `transactionStatus` | [`TransactionStatus \| undefined`](../../doc/models/transaction-status.md) | Optional | - |
| `entryMode` | [`EntryMode \| undefined`](../../doc/models/entry-mode.md) | Optional | - |
| `avsResponseCode` | [`AvsResponseCode \| undefined`](../../doc/models/avs-response-code.md) | Optional | - |
| `cardholderId` | [`CardholderId \| undefined`](../../doc/models/cardholder-id.md) | Optional | - |
| `sequenceNumber` | `string \| undefined` | Optional | Te unique order identifier indicating the transaction or event sequence.<br><br>**Constraints**: *Maximum Length*: `6` |
| `authorizationIdentifier` | `string \| undefined` | Optional | The ecommerce authorization identifier.<br><br>**Constraints**: *Maximum Length*: `36` |
| `customerIdentifier` | `string \| undefined` | Optional | The unique identifier of the purchaser associated with the transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `merchantOrderIdentifier` | `string \| undefined` | Optional | The merchant-designated identifier for this transaction.<br><br>**Constraints**: *Maximum Length*: `25` |
| `campaign` | `string \| undefined` | Optional | The merchant-specified identifier used to track transactions associated with specific marketing campaigns.<br><br>**Constraints**: *Maximum Length*: `25` |
| `affiliate` | `string \| undefined` | Optional | The merchant-specified identifier used to track transactions associated with your affiliate organizations.<br><br>**Constraints**: *Maximum Length*: `25` |
| `merchantGroupingIdentifier` | `string \| undefined` | Optional | The merchant-specified identifier for grouping transactions by an additional transaction level id outside of affiliate or campaign.<br><br>**Constraints**: *Maximum Length*: `25` |
| `reportGroup` | `string \| undefined` | Optional | The reporting group category to which the transaction belongs.<br><br>**Constraints**: *Maximum Length*: `25` |
| `aci` | [`Aci \| undefined`](../../doc/models/aci.md) | Optional | - |
| `mailPhoneIndicator` | [`MailPhoneIndicator \| undefined`](../../doc/models/mail-phone-indicator.md) | Optional | - |
| `originType` | [`OriginType \| undefined`](../../doc/models/origin-type.md) | Optional | - |
| `validationCode` | `string \| undefined` | Optional | The validation code for Visa card network transactions.<br><br>**Constraints**: *Maximum Length*: `4` |
| `posRegisterNumber` | `string \| undefined` | Optional | The unique identifier assigned to a point-of-sale terminal for tracking transactions and managing sales data.<br><br>**Constraints**: *Maximum Length*: `4` |
| `terminalNumber` | `string \| undefined` | Optional | The eight-digit sequence of characters used by financial institutions to monitor which terminal is used to process a transaction.<br><br>**Constraints**: *Maximum Length*: `20` |
| `referenceNumber` | `string \| undefined` | Optional | The key to uniquely identify a card transaction based on the ISO 8583 standard.<br><br>**Constraints**: *Maximum Length*: `23` |
| `draftLocator` | `string \| undefined` | Optional | The merchant reference or draft locator number.<br><br>**Constraints**: *Maximum Length*: `11` |
| `terminalCapability` | [`TerminalCapability \| undefined`](../../doc/models/terminal-capability.md) | Optional | - |
| `arrivalDate` | `string \| undefined` | Optional | The date when funds or securities are delivered to complete the transaction. |
| `settlementType` | `string \| undefined` | Optional | The classification of the transaction processing method for financial reconciliation.<br><br>**Constraints**: *Maximum Length*: `1` |
| `signatureDebitConversion` | `boolean \| undefined` | Optional | Process of converting debit card transactions to signature based transactions. Possible values are True or False. |
| `terminalId` | `string \| undefined` | Optional | The unique 15-digit identification number for the terminal.<br><br>**Constraints**: *Maximum Length*: `15` |
| `terminalAddress` | `string \| undefined` | Optional | The location identifier or address for the physical point-of-sale device or processing equipment.<br><br>**Constraints**: *Maximum Length*: `40` |
| `terminalCity` | `string \| undefined` | Optional | The city where the physical point-of-sale device or processing equipment is located.<br><br>**Constraints**: *Maximum Length*: `28` |
| `terminalState` | `string \| undefined` | Optional | The state where the physical point-of-sale device or processing equipment is located.<br><br>**Constraints**: *Maximum Length*: `2` |
| `tieBreaker` | `string \| undefined` | Optional | Mechanism to resolve disputes or conflicts in settlements.<br><br>**Constraints**: *Maximum Length*: `6` |
| `oldAuthorizationAmount` | `number \| undefined` | Optional | The amount of the previous transaction a merchant submitted to the customer's issuing bank for approval. |
| `batchNumber` | `number \| undefined` | Optional | The 11-byte unique identifier assigned to a group of transactions that were handled together as a single unit.<br><br>**Constraints**: `<= 11` |
| `cashbackAmount` | `number \| undefined` | Optional | The amount refunded to the cardholder's account that is a small percentage of the sum spent on purchases.<br><br>**Constraints**: `>= 0`, `<= 99999999.99` |
| `gratuityAmount` | `number \| undefined` | Optional | The additional amount given in appreciation for a service.<br><br>**Constraints**: `>= 0`, `<= 99999999.99` |
| `networkId` | `string \| undefined` | Optional | Indicates network id<br><br>**Constraints**: *Maximum Length*: `5` |
| `networkGroup` | [`NetworkGroup \| undefined`](../../doc/models/network-group.md) | Optional | - |
| `originalReAuthorizationReason` | `string \| undefined` | Optional | The initial justification for reauthorizing a transaction.<br><br>**Constraints**: *Maximum Length*: `1` |
| `voucherNumber` | `string \| undefined` | Optional | The unique reference number associated with a voucher.<br><br>**Constraints**: *Maximum Length*: `10` |
| `posConditionCode` | [`PosConditionCode \| undefined`](../../doc/models/pos-condition-code.md) | Optional | - |
| `toAccountType` | [`CodeAndDescription \| undefined`](../../doc/models/code-and-description.md) | Optional | The unique identifier and the brief description. |
| `fromAccountType` | [`CodeAndDescription \| undefined`](../../doc/models/code-and-description.md) | Optional | The unique identifier and the brief description. |
| `remainingBalance` | `number \| undefined` | Optional | The amount still owed after a payment.<br><br>**Constraints**: `>= 0`, `<= 999999999.99` |
| `settled` | `boolean \| undefined` | Optional | If a financial transaction is completed and settled. |
| `pinLess` | [`PinLess \| undefined`](../../doc/models/pin-less.md) | Optional | - |
| `accountNameInquiry` | [`AccountNameInquiry \| undefined`](../../doc/models/account-name-inquiry.md) | Optional | - |
| `mastercardTransactionLinkId` | `string \| undefined` | Optional | The unique identifier associated with a specific transaction that helps in tracking and reconciling payments across different systems.<br><br>**Constraints**: *Maximum Length*: `22` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transactionId": "141715459519",
  "processDate": "2022-06-16",
  "authorizationAmount": 100.04,
  "approvedAmount": 29.04,
  "authorizationCode": "73994M",
  "sequenceNumber": "34",
  "authorizationIdentifier": "6T78",
  "customerIdentifier": "G768",
  "merchantOrderIdentifier": "A453",
  "campaign": "D453",
  "affiliate": "G123",
  "merchantGroupingIdentifier": "1098675",
  "reportGroup": "E874",
  "validationCode": "TN2S",
  "posRegisterNumber": "0050",
  "terminalNumber": "D0640450",
  "referenceNumber": "2444677778440029",
  "draftLocator": "65678787979",
  "arrivalDate": "2024-02-16",
  "settlementType": "B",
  "signatureDebitConversion": true,
  "terminalId": "90A12312376548",
  "terminalAddress": "210 11TH ST",
  "terminalCity": "HUNTINGTON",
  "terminalState": "WV",
  "tieBreaker": "AB3645",
  "oldAuthorizationAmount": 104.33,
  "cashbackAmount": 9.06,
  "gratuityAmount": 1.33,
  "networkId": "STAR",
  "originalReAuthorizationReason": "X",
  "voucherNumber": "484426",
  "remainingBalance": 9.09,
  "settled": false,
  "mastercardTransactionLinkID": "7412589630123456789234",
  "transactionDateTime": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

