
# Derivatives Exchanges Id

*This model accepts additional fields of type interface{}.*

## Structure

`DerivativesExchangesId`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Derivatives exchange name |
| `OpenInterestBtc` | [`*float64`](../../doc/models/precision.md) | Required | Derivatives exchange open interest in BTC |
| `TradeVolume24HBtc` | `string` | Required | Derivatives exchange trade volume in BTC in 24 hours |
| `NumberOfPerpetualPairs` | `int` | Required | Number of perpetual pairs in the derivatives exchange |
| `NumberOfFuturesPairs` | `int` | Required | Number of futures pairs in the derivatives exchange |
| `Image` | `string` | Required | Derivatives exchange image URL |
| `YearEstablished` | `*int` | Required | Derivatives exchange established year |
| `Country` | `*string` | Required | Derivatives exchange incorporated country |
| `Description` | `string` | Required | Derivatives exchange description |
| `Url` | `string` | Required | Derivatives exchange website URL |
| `Tickers` | [`[]models.Ticker4`](../../doc/models/ticker-4.md) | Optional | Derivative tickers data, available when include_tickers is specified |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    derivativesExchangesId := models.DerivativesExchangesId{
        Name:                   "name8",
        OpenInterestBtc:        models.ToPointer(float64(150.58)),
        TradeVolume24HBtc:      "trade_volume_24h_btc8",
        NumberOfPerpetualPairs: 136,
        NumberOfFuturesPairs:   100,
        Image:                  "image8",
        YearEstablished:        models.ToPointer(8),
        Country:                models.ToPointer("country2"),
        Description:            "description2",
        Url:                    "url2",
        Tickers:                []models.Ticker4{
            models.Ticker4{
                Symbol:               "symbol8",
                Base:                 "base6",
                Target:               "target2",
                CoinId:               "coin_id6",
                TargetCoinId:         "target_coin_id2",
                TradeUrl:             "trade_url6",
                ContractType:         "contract_type8",
                Last:                 float64(99.8),
                H24PercentageChange:  float64(205.66),
                Index:                float64(29.04),
                IndexBasisPercentage: float64(99.64),
                BidAskSpread:         float64(242.16),
                FundingRate:          float64(72.18),
                OpenInterestUsd:      float64(192.82),
                H24Volume:            float64(111.68),
                ConvertedVolume:      models.ConvertedVolume4{
                    Btc:                  models.ToPointer("btc0"),
                    Eth:                  models.ToPointer("eth8"),
                    Usd:                  models.ToPointer("usd8"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                ConvertedLast:        models.ConvertedLast4{
                    Btc:                  models.ToPointer("btc6"),
                    Eth:                  models.ToPointer("eth4"),
                    Usd:                  models.ToPointer("usd4"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                LastTraded:           float64(151.68),
                ExpiredAt:            models.ToPointer(float64(1.6)),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            models.Ticker4{
                Symbol:               "symbol8",
                Base:                 "base6",
                Target:               "target2",
                CoinId:               "coin_id6",
                TargetCoinId:         "target_coin_id2",
                TradeUrl:             "trade_url6",
                ContractType:         "contract_type8",
                Last:                 float64(99.8),
                H24PercentageChange:  float64(205.66),
                Index:                float64(29.04),
                IndexBasisPercentage: float64(99.64),
                BidAskSpread:         float64(242.16),
                FundingRate:          float64(72.18),
                OpenInterestUsd:      float64(192.82),
                H24Volume:            float64(111.68),
                ConvertedVolume:      models.ConvertedVolume4{
                    Btc:                  models.ToPointer("btc0"),
                    Eth:                  models.ToPointer("eth8"),
                    Usd:                  models.ToPointer("usd8"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                ConvertedLast:        models.ConvertedLast4{
                    Btc:                  models.ToPointer("btc6"),
                    Eth:                  models.ToPointer("eth4"),
                    Usd:                  models.ToPointer("usd4"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                LastTraded:           float64(151.68),
                ExpiredAt:            models.ToPointer(float64(1.6)),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        AdditionalProperties:   map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

