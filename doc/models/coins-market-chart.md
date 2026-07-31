
# Coins Market Chart

*This model accepts additional fields of type interface{}.*

## Structure

`CoinsMarketChart`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Prices` | [`[][]float64`](../../doc/models/precision.md) | Required | Price data points as [timestamp, price] pairs |
| `MarketCaps` | [`[][]float64`](../../doc/models/precision.md) | Required | Market cap data points as [timestamp, market_cap] pairs |
| `TotalVolumes` | [`[][]float64`](../../doc/models/precision.md) | Required | Total volume data points as [timestamp, volume] pairs |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    coinsMarketChart := models.CoinsMarketChart{
        Prices:               [][]float64{
            {
                float64(158.33),
                float64(158.34),
                float64(158.35),
            },
            {
                float64(158.33),
                float64(158.34),
                float64(158.35),
            },
            {
                float64(158.33),
                float64(158.34),
                float64(158.35),
            },
        },
        MarketCaps:           [][]float64{
            {
                float64(178.35),
            },
        },
        TotalVolumes:         [][]float64{
            {
                float64(113.24),
                float64(113.25),
                float64(113.26),
            },
            {
                float64(113.24),
                float64(113.25),
                float64(113.26),
            },
            {
                float64(113.24),
                float64(113.25),
                float64(113.26),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

