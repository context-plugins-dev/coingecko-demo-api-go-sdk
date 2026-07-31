
# Coin 1

*This model accepts additional fields of type interface{}.*

## Structure

`Coin1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Item` | [`models.Item`](../../doc/models/item.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    coin1 := models.Coin1{
        Item:                 models.Item{
            Id:                   "id2",
            CoinId:               118,
            Name:                 "name2",
            Symbol:               "symbol4",
            MarketCapRank:        162,
            Thumb:                "thumb0",
            Small:                "small6",
            Large:                "large4",
            Slug:                 "slug6",
            PriceBtc:             float64(212.04),
            Score:                28,
            Data:                 models.Data2{
                Price:                    float64(148.58),
                PriceBtc:                 "price_btc2",
                PriceChangePercentage24H: map[string]float64{
                    "key0": float64(92.11),
                    "key1": float64(92.12),
                    "key2": float64(92.13),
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
            },
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

