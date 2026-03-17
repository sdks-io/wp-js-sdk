
# Settlement Batches Hierarchy

The entity and its hierarchy level.

*This model accepts additional fields of type unknown.*

## Structure

`SettlementBatchesHierarchy`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `storeNumber` | `string \| undefined` | Optional | The lowest roll-up level in the hierarchy system, grouping multiple merchant account numbers (MIDs) used in a single merchant location. The Store/Locations are used to link multiple merchant numbers assigned to different terminals and/or business lines (MCC’s). A Store Number is nine digits and unique to a particular Chain.<br><br>**Constraints**: *Maximum Length*: `9` |
| `merchantId` | `string \| undefined` | Optional | The identifier code associated with a given merchant under a Store-level hierarchy.<br><br>**Constraints**: *Maximum Length*: `16` |
| `chainName` | `string \| undefined` | Optional | The name associated with a given merchant under a chain-level hierarchy.<br><br>**Constraints**: *Maximum Length*: `40` |
| `merchantName` | `string \| undefined` | Optional | The name of a business or registered name of the company or entity operating the business.<br><br>**Constraints**: *Maximum Length*: `40` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "storeNumber": "000000001",
  "merchantId": "2555091034216",
  "chainName": "ABC KLM Tech",
  "merchantName": "CLIENT SERVICES TEST",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

