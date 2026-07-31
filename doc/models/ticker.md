
# Ticker

*This model accepts additional fields of type interface{}.*

## Structure

`Ticker`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Base` | `string` | Required | Ticker base currency |
| `Target` | `string` | Required | Ticker target currency |
| `Market` | [`models.Market`](../../doc/models/market.md) | Required | Exchange information |
| `Last` | [`float64`](../../doc/models/precision.md) | Required | Last price |
| `Volume` | [`float64`](../../doc/models/precision.md) | Required | Trading volume |
| `CostToMoveUpUsd` | [`*float64`](../../doc/models/precision.md) | Optional | Cost to move price up by 2% in USD |
| `CostToMoveDownUsd` | [`*float64`](../../doc/models/precision.md) | Optional | Cost to move price down by 2% in USD |
| `ConvertedLast` | [`models.ConvertedLast`](../../doc/models/converted-last.md) | Required | Converted last price |
| `ConvertedVolume` | [`models.ConvertedVolume`](../../doc/models/converted-volume.md) | Required | Converted trading volume |
| `TrustScore` | `*string` | Required | Trust score |
| `BidAskSpreadPercentage` | [`float64`](../../doc/models/precision.md) | Required | Bid-ask spread percentage |
| `Timestamp` | `string` | Required | Ticker timestamp |
| `LastTradedAt` | `string` | Required | Last traded timestamp |
| `LastFetchAt` | `string` | Required | Last fetch timestamp |
| `IsAnomaly` | `bool` | Required | Whether ticker is anomalous |
| `IsStale` | `bool` | Required | Whether ticker is stale |
| `TradeUrl` | `string` | Required | Trade URL |
| `TokenInfoUrl` | `*string` | Required | Token info URL |
| `CoinId` | `string` | Required | Base currency coin ID |
| `TargetCoinId` | `string` | Required | Target currency coin ID |
| `CoinMcapUsd` | [`float64`](../../doc/models/precision.md) | Required | Coin market cap in USD |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    ticker := models.Ticker{
        Base:                   "base8",
        Target:                 "target0",
        Market:                 models.Market{
            Name:                 models.ToPointer("name0"),
            Identifier:           models.ToPointer("identifier2"),
            HasTradingIncentive:  models.ToPointer(false),
            Logo:                 models.ToPointer("logo6"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Last:                   float64(40.28),
        Volume:                 float64(95.58),
        CostToMoveUpUsd:        models.ToPointer(float64(61.48)),
        CostToMoveDownUsd:      models.ToPointer(float64(246)),
        ConvertedLast:          models.ConvertedLast{
            Btc:                  models.ToPointer(float64(30.96)),
            Eth:                  models.ToPointer(float64(71.74)),
            Usd:                  models.ToPointer(float64(5.04)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        ConvertedVolume:        models.ConvertedVolume{
            Btc:                  models.ToPointer(float64(54.2)),
            Eth:                  models.ToPointer(float64(94.98)),
            Usd:                  models.ToPointer(float64(28.28)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        TrustScore:             models.ToPointer("trust_score2"),
        BidAskSpreadPercentage: float64(196.6),
        Timestamp:              "timestamp0",
        LastTradedAt:           "last_traded_at6",
        LastFetchAt:            "last_fetch_at2",
        IsAnomaly:              false,
        IsStale:                false,
        TradeUrl:               "trade_url8",
        TokenInfoUrl:           models.ToPointer("token_info_url4"),
        CoinId:                 "coin_id8",
        TargetCoinId:           "target_coin_id4",
        CoinMcapUsd:            float64(62.64),
        AdditionalProperties:   map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

