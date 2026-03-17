
# Processdaterange

All dates including and between a specified start and end date.

*This model accepts additional fields of type unknown.*

## Structure

`Processdaterange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fromDate` | `string \| undefined` | Optional | The starting date of the particular time period. |
| `toDate` | `string \| undefined` | Optional | The end date of the particular time period. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fromDate": "2021-12-01",
  "toDate": "2021-12-01",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

