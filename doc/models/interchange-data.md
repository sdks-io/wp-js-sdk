
# Interchange Data

Refers to interchange data.

*This model accepts additional fields of type unknown.*

## Structure

`InterchangeData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tieBreaker` | `string \| undefined` | Optional | Mechanism to resolve disputes or conflicts in settlements.<br><br>**Constraints**: *Maximum Length*: `6` |
| `interchangeFees` | `number \| undefined` | Optional | Fees between banks for processing credit and debit transactions interchangeably.<br><br>**Constraints**: `>= 0`, `<= 1000000000` |
| `surchargeAmount` | `number \| undefined` | Optional | An additional fee added to the original cost or payment.<br><br>**Constraints**: `>= 0`, `<= 999999.999999999` |
| `merchantSurchargeAmount` | `number \| undefined` | Optional | An additional fee imposed by a merchant for using a particular payment method or service.<br><br>**Constraints**: `>= 0`, `<= 999999.999999999` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tieBreaker": "AB3645",
  "interchangeFees": 14857.49,
  "surchargeAmount": 893.56,
  "merchantSurchargeAmount": 9845.87,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

