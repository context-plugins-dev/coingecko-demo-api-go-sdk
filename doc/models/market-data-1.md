
# Market Data 1

Market data

*This model accepts additional fields of type interface{}.*

## Structure

`MarketData1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CurrentPrice` | [`map[string]float64`](../../doc/models/precision.md) | Optional | Current price in target currency |
| `TotalValueLocked` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Total value locked |
| `McapToTvlRatio` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Market cap to TVL ratio |
| `FdvToTvlRatio` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | FDV to TVL ratio |
| `Roi` | [`models.Optional[models.Roi]`](../../doc/models/roi.md) | Optional | Return on investment |
| `Ath` | [`map[string]float64`](../../doc/models/precision.md) | Optional | All-time high in target currency |
| `AthChangePercentage` | [`map[string]float64`](../../doc/models/precision.md) | Optional | All-time high change percentage |
| `AthDate` | `map[string]string` | Optional | All-time high date |
| `Atl` | [`map[string]float64`](../../doc/models/precision.md) | Optional | All-time low in target currency |
| `AtlChangePercentage` | [`map[string]float64`](../../doc/models/precision.md) | Optional | All-time low change percentage |
| `AtlDate` | `map[string]string` | Optional | All-time low date |
| `MarketCap` | [`map[string]float64`](../../doc/models/precision.md) | Optional | Market cap in target currency |
| `FullyDilutedValuation` | [`map[string]float64`](../../doc/models/precision.md) | Optional | Fully diluted valuation in target currency |
| `MarketCapFdvRatio` | [`*float64`](../../doc/models/precision.md) | Optional | Market cap to FDV ratio |
| `MarketCapRank` | `models.Optional[int]` | Optional | Market cap rank |
| `OutstandingTokenValueUsd` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Outstanding token value in USD |
| `MarketCapRankWithRehypothecated` | `models.Optional[int]` | Optional | Market cap rank including rehypothecated tokens |
| `TotalVolume` | [`map[string]float64`](../../doc/models/precision.md) | Optional | Total trading volume in target currency |
| `High24H` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 24h price high in target currency |
| `Low24H` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 24h price low in target currency |
| `PriceChange24H` | [`*float64`](../../doc/models/precision.md) | Optional | 24h price change in target currency |
| `PriceChangePercentage24H` | [`*float64`](../../doc/models/precision.md) | Optional | 24h price change percentage |
| `PriceChangePercentage7D` | [`*float64`](../../doc/models/precision.md) | Optional | 7d price change percentage |
| `PriceChangePercentage14D` | [`*float64`](../../doc/models/precision.md) | Optional | 14d price change percentage |
| `PriceChangePercentage30D` | [`*float64`](../../doc/models/precision.md) | Optional | 30d price change percentage |
| `PriceChangePercentage60D` | [`*float64`](../../doc/models/precision.md) | Optional | 60d price change percentage |
| `PriceChangePercentage200D` | [`*float64`](../../doc/models/precision.md) | Optional | 200d price change percentage |
| `PriceChangePercentage1Y` | [`*float64`](../../doc/models/precision.md) | Optional | 1y price change percentage |
| `MarketCapChange24H` | [`*float64`](../../doc/models/precision.md) | Optional | 24h market cap change in target currency |
| `MarketCapChangePercentage24H` | [`*float64`](../../doc/models/precision.md) | Optional | 24h market cap change percentage |
| `PriceChange24HInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 24h price change in target currency |
| `PriceChangePercentage1HInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 1h price change percentage per currency |
| `PriceChangePercentage24HInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 24h price change percentage per currency |
| `PriceChangePercentage7DInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 7d price change percentage per currency |
| `PriceChangePercentage14DInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 14d price change percentage per currency |
| `PriceChangePercentage30DInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 30d price change percentage per currency |
| `PriceChangePercentage60DInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 60d price change percentage per currency |
| `PriceChangePercentage200DInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 200d price change percentage per currency |
| `PriceChangePercentage1YInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 1y price change percentage per currency |
| `MarketCapChange24HInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 24h market cap change in target currency |
| `MarketCapChangePercentage24HInCurrency` | [`map[string]float64`](../../doc/models/precision.md) | Optional | 24h market cap change percentage per currency |
| `TotalSupply` | [`*float64`](../../doc/models/precision.md) | Optional | Total supply |
| `MaxSupply` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Max supply |
| `MaxSupplyInfinite` | `*bool` | Optional | Max supply infinite |
| `CirculatingSupply` | [`*float64`](../../doc/models/precision.md) | Optional | Circulating supply |
| `OutstandingSupply` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Tokens outstanding in the market |
| `LastUpdated` | `*string` | Optional | Market data last updated timestamp |
| `Sparkline7D` | [`[]float64`](../../doc/models/precision.md) | Optional | Sparkline 7-day price data |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    marketData1 := models.MarketData1{
        CurrentPrice:                           map[string]float64{
            "key0": float64(159.25),
            "key1": float64(159.26),
            "key2": float64(159.27),
        },
        TotalValueLocked:                       models.NewOptional(models.ToPointer(float64(117.04))),
        McapToTvlRatio:                         models.NewOptional(models.ToPointer(float64(169.56))),
        FdvToTvlRatio:                          models.NewOptional(models.ToPointer(float64(136.66))),
        Roi:                                    models.NewOptional(models.ToPointer(models.Roi{
            Times:                models.ToPointer(float64(28.88)),
            Currency:             models.ToPointer("currency0"),
            Percentage:           models.ToPointer(float64(145.98)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        })),
        AdditionalProperties:                   map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

