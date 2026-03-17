
# Credit Premium Payback Details

Provides information on payback related details.

*This model accepts additional fields of type unknown.*

## Structure

`CreditPremiumPaybackDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `indicatorPassed` | `boolean \| undefined` | Optional | Possible values are True or False. |
| `eligibleBin` | `boolean \| undefined` | Optional | Possible values are True or False. |
| `eligible` | `boolean \| undefined` | Optional | Possible values are True or False. |
| `redemptionAccepted` | `boolean \| undefined` | Optional | Possible values are True or False. |
| `redemptionAmount` | `number \| undefined` | Optional | Indicates the early repayment charges.<br><br>**Constraints**: `>= 0`, `<= 999999999.99` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "indicatorPassed": false,
  "eligibleBIN": false,
  "eligible": false,
  "redemptionAccepted": false,
  "redemptionAmount": 200.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

