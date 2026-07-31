
# Ticker 4

*This model accepts additional fields of type interface{}.*

## Structure

`Ticker4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Symbol` | `string` | Required | Derivative ticker symbol |
| `Base` | `string` | Required | Derivative base asset |
| `Target` | `string` | Required | Derivative target asset |
| `CoinId` | `string` | Required | Derivative base asset coin ID |
| `TargetCoinId` | `string` | Required | Derivative target asset coin ID |
| `TradeUrl` | `string` | Required | Derivative trade URL |
| `ContractType` | `string` | Required | Derivative contract type |
| `Last` | [`float64`](../../doc/models/precision.md) | Required | Derivative last price |
| `H24PercentageChange` | [`float64`](../../doc/models/precision.md) | Required | Derivative price percentage change in 24 hours |
| `Index` | [`float64`](../../doc/models/precision.md) | Required | Derivative underlying asset price |
| `IndexBasisPercentage` | [`float64`](../../doc/models/precision.md) | Required | Difference of derivative price and index price in percentage |
| `BidAskSpread` | [`float64`](../../doc/models/precision.md) | Required | Derivative bid-ask spread |
| `FundingRate` | [`float64`](../../doc/models/precision.md) | Required | Derivative funding rate |
| `OpenInterestUsd` | [`float64`](../../doc/models/precision.md) | Required | Derivative open interest in USD |
| `H24Volume` | [`float64`](../../doc/models/precision.md) | Required | Derivative volume in 24 hours |
| `ConvertedVolume` | [`models.ConvertedVolume4`](../../doc/models/converted-volume-4.md) | Required | Derivative converted volume |
| `ConvertedLast` | [`models.ConvertedLast4`](../../doc/models/converted-last-4.md) | Required | Derivative converted last price |
| `LastTraded` | [`float64`](../../doc/models/precision.md) | Required | Derivative last traded time in UNIX timestamp |
| `ExpiredAt` | [`*float64`](../../doc/models/precision.md) | Required | Derivative expiry time in UNIX timestamp |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    ticker4 := models.Ticker4{
        Symbol:               "symbol0",
        Base:                 "base4",
        Target:               "target6",
        CoinId:               "coin_id4",
        TargetCoinId:         "target_coin_id0",
        TradeUrl:             "trade_url4",
        ContractType:         "contract_type6",
        Last:                 float64(148.48),
        H24PercentageChange:  float64(197.94),
        Index:                float64(36.76),
        IndexBasisPercentage: float64(107.36),
        BidAskSpread:         float64(234.44),
        FundingRate:          float64(79.9),
        OpenInterestUsd:      float64(55.46),
        H24Volume:            float64(103.96),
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
        LastTraded:           float64(143.96),
        ExpiredAt:            models.ToPointer(float64(249.88)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

