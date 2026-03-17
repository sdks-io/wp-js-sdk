
# Paginationtype

Retrieves the numbers or marks used to indicate the sequence of pages.

*This model accepts additional fields of type unknown.*

## Structure

`Paginationtype`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pageNumber` | `number \| undefined` | Optional | The number of the specific page you want to retrieve. <br> The default is page number 0.<br><br>**Default**: `0`<br><br>**Constraints**: `<= 16777215` |
| `pageSize` | `number \| undefined` | Optional | The number of records that you would want to retrieve per page. <br> The default is 25 items per page.<br><br>**Default**: `25`<br><br>**Constraints**: `<= 2000` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "pageNumber": 2,
  "pageSize": 10,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

