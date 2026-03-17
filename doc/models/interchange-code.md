
# Interchange Code

*This model accepts additional fields of type unknown.*

## Structure

`InterchangeCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | The identifier code.<br><br>**Constraints**: *Maximum Length*: `6` |
| `description` | `string \| undefined` | Optional | The description of the code.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": "BD",
  "description": "Description",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

