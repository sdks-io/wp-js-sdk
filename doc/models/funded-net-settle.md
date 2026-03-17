
# Funded Net Settle

Funded transaction reconciliation process for net balance finalization.

*This model accepts additional fields of type unknown.*

## Structure

`FundedNetSettle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processorAmount` | `number \| undefined` | Optional | The final funds transferred to merchant accounts after processing fees deductions.<br><br>**Constraints**: `>= 0`, `<= 9999999999999.99` |
| `processorCount` | `number \| undefined` | Optional | The payment method based on processing capacity for settlements.<br><br>**Constraints**: `<= 9999` |
| `otherAmount` | `number \| undefined` | Optional | The final transaction balance after deducting external funding sources.<br><br>**Constraints**: `>= 0`, `<= 9999999999999.99` |
| `otherCount` | `number \| undefined` | Optional | The amount of financial transactions settled through external sources.<br><br>**Constraints**: `<= 9999` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "processorAmount": 29.04,
  "processorCount": 2,
  "otherAmount": 29.04,
  "otherCount": 14,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

