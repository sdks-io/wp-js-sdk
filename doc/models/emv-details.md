
# Emv Details

Provides information on the EMV details.

*This model accepts additional fields of type unknown.*

## Structure

`EmvDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction` | `boolean \| undefined` | Optional | True means the transaction is EMV. <br> False means the transaction is EMV fallback. |
| `offlineTransaction` | `boolean \| undefined` | Optional | True means the transaction didn't go out to the network for authorization. <br> False means the transaction did go out to the network for authorization. |
| `cardCapable` | `boolean \| undefined` | Optional | True means the card is an EMV capable card. <br> False means the card is not an EMV capable card. |
| `termCapable` | `boolean \| undefined` | Optional | True means the terminal is EMV capable. <br> False means the terminal is not EMV capable. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transaction": true,
  "offlineTransaction": true,
  "cardCapable": true,
  "termCapable": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

