
# Code and Description

The unique identifier and the brief description.

*This model accepts additional fields of type unknown.*

## Structure

`CodeAndDescription`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | The identifier code.<br><br>**Constraints**: *Maximum Length*: `3` |
| `shortDescription` | `string \| undefined` | Optional | The short description of the code.<br><br>**Constraints**: *Maximum Length*: `15` |
| `longDescription` | `string \| undefined` | Optional | The long description of the code.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": "BD",
  "longDescription": "long description",
  "shortDescription": "shortDescription2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

