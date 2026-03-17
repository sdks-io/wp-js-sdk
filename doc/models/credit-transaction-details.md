
# Credit Transaction Details

Provides transaction amount related information.

*This model accepts additional fields of type unknown.*

## Structure

`CreditTransactionDetails`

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
  "transactionDateTime": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

