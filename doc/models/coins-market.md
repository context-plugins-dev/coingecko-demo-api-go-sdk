
# Coins Market

*This model accepts additional fields of type interface{}.*

## Structure

`CoinsMarket`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Coin ID |
| `Symbol` | `string` | Required | Coin symbol |
| `Name` | `string` | Required | Coin name |
| `Image` | `string` | Required | Coin image URL |
| `CurrentPrice` | [`*float64`](../../doc/models/precision.md) | Required | Current price in target currency |
| `MarketCap` | [`*float64`](../../doc/models/precision.md) | Required | Market cap in target currency |
| `MarketCapRank` | `*int` | Required | Market cap rank |
| `FullyDilutedValuation` | [`*float64`](../../doc/models/precision.md) | Required | Fully diluted valuation in target currency |
| `TotalVolume` | [`*float64`](../../doc/models/precision.md) | Required | Total trading volume in target currency |
| `High24H` | [`*float64`](../../doc/models/precision.md) | Required | 24-hour price high in target currency |
| `Low24H` | [`*float64`](../../doc/models/precision.md) | Required | 24-hour price low in target currency |
| `PriceChange24H` | [`*float64`](../../doc/models/precision.md) | Required | 24-hour price change in target currency |
| `PriceChangePercentage24H` | [`*float64`](../../doc/models/precision.md) | Required | 24-hour price change percentage |
| `MarketCapChange24H` | [`*float64`](../../doc/models/precision.md) | Required | 24-hour market cap change in target currency |
| `MarketCapChangePercentage24H` | [`*float64`](../../doc/models/precision.md) | Required | 24-hour market cap change percentage |
| `CirculatingSupply` | [`*float64`](../../doc/models/precision.md) | Required | Circulating supply |
| `TotalSupply` | [`*float64`](../../doc/models/precision.md) | Required | Total supply |
| `MaxSupply` | [`*float64`](../../doc/models/precision.md) | Required | Max supply |
| `Ath` | [`*float64`](../../doc/models/precision.md) | Required | All-time high price in target currency |
| `AthChangePercentage` | [`*float64`](../../doc/models/precision.md) | Required | All-time high change percentage |
| `AthDate` | `*time.Time` | Required | All-time high date |
| `Atl` | [`*float64`](../../doc/models/precision.md) | Required | All-time low price in target currency |
| `AtlChangePercentage` | [`*float64`](../../doc/models/precision.md) | Required | All-time low change percentage |
| `AtlDate` | `*time.Time` | Required | All-time low date |
| `Roi` | [`*models.Roi2`](../../doc/models/roi-2.md) | Required | Return on investment data |
| `LastUpdated` | `time.Time` | Required | Last updated timestamp |
| `MarketCapRankWithRehypothecated` | `models.Optional[int]` | Optional | Market cap rank including rehypothecated tokens |
| `SparklineIn7D` | [`*models.SparklineIn7D`](../../doc/models/sparkline-in-7-d.md) | Optional | Sparkline price data for the last 7 days |
| `PriceChangePercentage1HInCurrency` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | 1-hour price change percentage in target currency |
| `PriceChangePercentage24HInCurrency` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | 24-hour price change percentage in target currency |
| `PriceChangePercentage7DInCurrency` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | 7-day price change percentage in target currency |
| `PriceChangePercentage14DInCurrency` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | 14-day price change percentage in target currency |
| `PriceChangePercentage30DInCurrency` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | 30-day price change percentage in target currency |
| `PriceChangePercentage200DInCurrency` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | 200-day price change percentage in target currency |
| `PriceChangePercentage1YInCurrency` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | 1-year price change percentage in target currency |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "log"
    "time"
    "coinGeckoDemoApi/models"
)

func main() {
    parseTime := func(layout, value string, errCallback func(error)) time.Time {
        dateTime, err := time.Parse(layout, value)
        if err != nil {
            errCallback(err) 
       }
        return dateTime
    }
    coinsMarket := models.CoinsMarket{
        Id:                                  "id6",
        Symbol:                              "symbol2",
        Name:                                "name6",
        Image:                               "image0",
        CurrentPrice:                        models.ToPointer(float64(207.02)),
        MarketCap:                           models.ToPointer(float64(220.54)),
        MarketCapRank:                       models.ToPointer(26),
        FullyDilutedValuation:               models.ToPointer(float64(171.88)),
        TotalVolume:                         models.ToPointer(float64(121.68)),
        High24H:                             models.ToPointer(float64(129.94)),
        Low24H:                              models.ToPointer(float64(141.82)),
        PriceChange24H:                      models.ToPointer(float64(45.94)),
        PriceChangePercentage24H:            models.ToPointer(float64(116.7)),
        MarketCapChange24H:                  models.ToPointer(float64(224.9)),
        MarketCapChangePercentage24H:        models.ToPointer(float64(206.58)),
        CirculatingSupply:                   models.ToPointer(float64(137.36)),
        TotalSupply:                         models.ToPointer(float64(115.24)),
        MaxSupply:                           models.ToPointer(float64(71.88)),
        Ath:                                 models.ToPointer(float64(111.52)),
        AthChangePercentage:                 models.ToPointer(float64(158.58)),
        AthDate:                             models.ToPointer(parseTime(time.RFC3339, "2016-03-13T12:52:32.123Z", func(err error) { log.Fatalln(err) })),
        Atl:                                 models.ToPointer(float64(244.4)),
        AtlChangePercentage:                 models.ToPointer(float64(47.94)),
        AtlDate:                             models.ToPointer(parseTime(time.RFC3339, "2016-03-13T12:52:32.123Z", func(err error) { log.Fatalln(err) })),
        Roi:                                 models.ToPointer(models.Roi2{
            Times:                models.ToPointer(float64(28.88)),
            Currency:             models.ToPointer("currency0"),
            Percentage:           models.ToPointer(float64(145.98)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        LastUpdated:                         parseTime(time.RFC3339, "2016-03-13T12:52:32.123Z", func(err error) { log.Fatalln(err) }),
        MarketCapRankWithRehypothecated:     models.NewOptional(models.ToPointer(242)),
        SparklineIn7D:                       models.ToPointer(models.SparklineIn7D{
            Price:                {
                float64(192),
                float64(191.99),
            },
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        PriceChangePercentage1HInCurrency:   models.NewOptional(models.ToPointer(float64(58.48))),
        PriceChangePercentage24HInCurrency:  models.NewOptional(models.ToPointer(float64(141.28))),
        PriceChangePercentage7DInCurrency:   models.NewOptional(models.ToPointer(float64(92.46))),
        AdditionalProperties:                map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

