
# Other Services

Provides information on the other services related details.

*This model accepts additional fields of type unknown.*

## Structure

`OtherServices`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `levelIndicator` | [`LevelIndicator \| undefined`](../../doc/models/level-indicator.md) | Optional | - |
| `reAuthorizationAttemptsCount` | `string \| undefined` | Optional | The number of times reauthorization has been attempted.<br><br>**Constraints**: *Maximum Length*: `4` |
| `signatureCapabilitiesIndicator` | [`SignatureCapabilitiesIndicator \| undefined`](../../doc/models/signature-capabilities-indicator.md) | Optional | - |
| `signatureCompression` | [`SignatureCompression \| undefined`](../../doc/models/signature-compression.md) | Optional | - |
| `signatureEncryptKey` | `string \| undefined` | Optional | Indicates the encryption key of the signature.<br><br>**Constraints**: *Maximum Length*: `4` |
| `signatureEncryptMethod` | `string \| undefined` | Optional | Used to verify the encryption method.<br><br>**Constraints**: *Maximum Length*: `2` |
| `signaturePen` | [`SignaturePen \| undefined`](../../doc/models/signature-pen.md) | Optional | - |
| `standInIndicator` | [`StandInIndicator \| undefined`](../../doc/models/stand-in-indicator.md) | Optional | - |
| `standInLevel` | [`StandInLevel \| undefined`](../../doc/models/stand-in-level.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "reAuthorizationAttemptsCount": "6",
  "levelIndicator": {
    "code": "code4",
    "shortDescription": "shortDescription8",
    "longDescription": "longDescription6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "signatureCapabilitiesIndicator": {
    "code": "code8",
    "shortDescription": "shortDescription6",
    "longDescription": "longDescription0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "signatureCompression": {
    "code": "code8",
    "shortDescription": "shortDescription4",
    "longDescription": "longDescription0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "signatureEncryptKey": "signatureEncryptKey8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

