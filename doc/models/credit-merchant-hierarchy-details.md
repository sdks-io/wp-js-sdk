
# Credit Merchant Hierarchy Details

Provides the merchant related details.

*This model accepts additional fields of type unknown.*

## Structure

`CreditMerchantHierarchyDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hierarchy` | [`Hierarchy10 \| undefined`](../../doc/models/hierarchy-10.md) | Optional | - |
| `alternateMerchantId` | `string \| undefined` | Optional | An alternate 12-16 digit unique identifier assigned to each merchant.<br><br>**Constraints**: *Maximum Length*: `16` |
| `alternateStoreNumber` | `string \| undefined` | Optional | Alternate store number is a secondary ID used to uniquely identify a store within a merchant's hierarchy.<br><br>**Constraints**: *Maximum Length*: `9` |
| `merchantName` | `string \| undefined` | Optional | The name of a business or registered name of the company or entity operating the business.<br><br>**Constraints**: *Maximum Length*: `40` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "alternateMerchantId": "521112355854",
  "alternateStoreNumber": "147582547",
  "merchantName": "CLIENT SERVICES TEST",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

