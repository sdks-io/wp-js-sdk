
# Customer Fields

The customer details.

*This model accepts additional fields of type unknown.*

## Structure

`CustomerFields`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field1` | `string \| undefined` | Optional | Field one for the customer details.<br><br>**Constraints**: *Maximum Length*: `35` |
| `field2` | `string \| undefined` | Optional | Field two for the customer details.<br><br>**Constraints**: *Maximum Length*: `20` |
| `field3` | `string \| undefined` | Optional | Field three for the customer details.<br><br>**Constraints**: *Maximum Length*: `20` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "field1": "GC",
  "field2": "RealTime",
  "field3": "Report",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

