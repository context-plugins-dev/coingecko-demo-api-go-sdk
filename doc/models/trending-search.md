
# Trending Search

*This model accepts additional fields of type interface{}.*

## Structure

`TrendingSearch`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Coins` | [`[]models.Coin1`](../../doc/models/coin-1.md) | Required | - |
| `Nfts` | [`[]models.Nft1`](../../doc/models/nft-1.md) | Required | - |
| `Categories` | [`[]models.Category2`](../../doc/models/category-2.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    trendingSearch := models.TrendingSearch{
        Coins:                []models.Coin1{
            models.Coin1{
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
            },
        },
        Nfts:                 []models.Nft1{
            models.Nft1{
                Id:                            "id2",
                Name:                          "name2",
                Symbol:                        "symbol6",
                Thumb:                         "thumb0",
                NftContractId:                 84,
                NativeCurrencySymbol:          "native_currency_symbol4",
                FloorPriceInNativeCurrency:    float64(61.32),
                FloorPrice24HPercentageChange: float64(88.84),
                Data:                          models.Data3{
                    FloorPrice:                         "floor_price8",
                    FloorPriceInUsd24HPercentageChange: "floor_price_in_usd_24h_percentage_change0",
                    H24Volume:                          "h24_volume8",
                    H24AverageSalePrice:                "h24_average_sale_price8",
                    Sparkline:                          "sparkline8",
                    Content:                            models.ToPointer(models.Content{
                        Title:                models.ToPointer("title0"),
                        Description:          models.ToPointer("description6"),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    }),
                    AdditionalProperties:               map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                AdditionalProperties:          map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        Categories:           []models.Category2{
            models.Category2{
                Id:                   16,
                Name:                 "name8",
                Top3CoinsImages:      []string{
                    "top_3_coins_images0",
                    "top_3_coins_images1",
                },
                MarketCap1HChange:    float64(72.34),
                Slug:                 "slug2",
                CoinsCount:           "coins_count0",
                Data:                 models.Data4{
                    MarketCap:                    float64(184.2),
                    MarketCapBtc:                 float64(21.84),
                    TotalVolume:                  float64(14.42),
                    TotalVolumeBtc:               float64(197.04),
                    MarketCapChangePercentage24H: map[string]float64{
                        "key0": float64(226.93),
                        "key1": float64(226.94),
                        "key2": float64(226.95),
                    },
                    Sparkline:                    "sparkline8",
                    AdditionalProperties:         map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                AdditionalProperties: map[string]interface{}{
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

