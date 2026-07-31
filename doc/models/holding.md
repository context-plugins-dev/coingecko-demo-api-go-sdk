
# Holding

*This model accepts additional fields of type interface{}.*

## Structure

`Holding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CoinId` | `string` | Required | Coin ID |
| `Amount` | [`float64`](../../doc/models/precision.md) | Required | Amount of cryptocurrency held |
| `PercentageOfTotalSupply` | [`float64`](../../doc/models/precision.md) | Required | Percentage of total crypto supply |
| `AmountPerShare` | [`float64`](../../doc/models/precision.md) | Required | Amount of cryptocurrency per share |
| `EntityValueUsdPercentage` | [`float64`](../../doc/models/precision.md) | Required | Percentage of entity's total treasury value |
| `CurrentValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Current value of holdings in USD |
| `TotalEntryValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Total entry cost in USD |
| `AverageEntryValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Average entry cost per unit in USD |
| `UnrealizedPnl` | [`float64`](../../doc/models/precision.md) | Required | Unrealized profit and loss for this holding |
| `HoldingAmountChange` | [`*models.HoldingAmountChange`](../../doc/models/holding-amount-change.md) | Optional | Holding amount changes over different timeframes |
| `HoldingChangePercentage` | [`*models.HoldingChangePercentage`](../../doc/models/holding-change-percentage.md) | Optional | Holding change percentages over different timeframes |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    holding := models.Holding{
        CoinId:                   "coin_id8",
        Amount:                   float64(237.94),
        PercentageOfTotalSupply:  float64(57.12),
        AmountPerShare:           float64(167.9),
        EntityValueUsdPercentage: float64(131.74),
        CurrentValueUsd:          float64(60.3),
        TotalEntryValueUsd:       float64(165.38),
        AverageEntryValueUsd:     float64(5.6),
        UnrealizedPnl:            float64(199.9),
        HoldingAmountChange:      models.ToPointer(models.HoldingAmountChange{
            M7D:                  models.ToPointer(float64(136.38)),
            M14D:                 models.ToPointer(float64(197.9)),
            M30D:                 models.ToPointer(float64(160.12)),
            M90D:                 models.ToPointer(float64(188.62)),
            M1Y:                  models.ToPointer(float64(142.24)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        HoldingChangePercentage:  models.ToPointer(models.HoldingChangePercentage{
            M7D:                  models.ToPointer(float64(88.66)),
            M14D:                 models.ToPointer(float64(150.18)),
            M30D:                 models.ToPointer(float64(112.4)),
            M90D:                 models.ToPointer(float64(19.66)),
            M1Y:                  models.ToPointer(float64(94.52)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

