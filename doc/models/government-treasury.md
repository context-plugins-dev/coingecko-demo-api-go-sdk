
# Government Treasury

*This model accepts additional fields of type interface{}.*

## Structure

`GovernmentTreasury`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalHoldings` | [`float64`](../../doc/models/precision.md) | Required | Total crypto holdings |
| `TotalValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Total crypto holdings value in USD |
| `MarketCapDominance` | [`float64`](../../doc/models/precision.md) | Required | Market cap dominance percentage |
| `Governments` | [`[]models.Government`](../../doc/models/government.md) | Required | List of governments holding crypto |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    governmentTreasury := models.GovernmentTreasury{
        TotalHoldings:        float64(25.46),
        TotalValueUsd:        float64(182.1),
        MarketCapDominance:   float64(103.78),
        Governments:          []models.Government{
            models.Government{
                Name:                    "name4",
                Symbol:                  models.ToPointer("symbol4"),
                Country:                 "country8",
                TotalHoldings:           float64(170.96),
                TotalEntryValueUsd:      float64(124.9),
                TotalCurrentValueUsd:    float64(254.12),
                PercentageOfTotalSupply: float64(16.64),
                AdditionalProperties:    map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

