
# Data 2

*This model accepts additional fields of type interface{}.*

## Structure

`Data2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Price` | [`float64`](../../doc/models/precision.md) | Required | Coin price in USD |
| `PriceBtc` | `string` | Required | Coin price in BTC |
| `PriceChangePercentage24H` | [`map[string]float64`](../../doc/models/precision.md) | Required | Coin price change percentage in 24 hours by currency |
| `MarketCap` | `string` | Required | Coin market cap in USD |
| `MarketCapBtc` | `string` | Required | Coin market cap in BTC |
| `TotalVolume` | `string` | Required | Coin total volume in USD |
| `TotalVolumeBtc` | `string` | Required | Coin total volume in BTC |
| `Sparkline` | `string` | Required | Coin sparkline image URL |
| `Content` | [`*models.Content`](../../doc/models/content.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data2 := models.Data2{
        Price:                    float64(43.38),
        PriceBtc:                 "price_btc2",
        PriceChangePercentage24H: map[string]float64{
            "key0": float64(242.91),
        },
        MarketCap:                "market_cap0",
        MarketCapBtc:             "market_cap_btc4",
        TotalVolume:              "total_volume2",
        TotalVolumeBtc:           "total_volume_btc4",
        Sparkline:                "sparkline8",
        Content:                  models.ToPointer(models.Content{
            Title:                models.ToPointer("title0"),
            Description:          models.ToPointer("description6"),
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

