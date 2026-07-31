
# Coins Id Tickers

*This model accepts additional fields of type interface{}.*

## Structure

`CoinsIdTickers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Coin name |
| `Tickers` | [`[]models.Ticker`](../../doc/models/ticker.md) | Required | List of tickers |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    coinsIdTickers := models.CoinsIdTickers{
        Name:                 "name6",
        Tickers:              []models.Ticker{
            models.Ticker{
                Base:                   "base6",
                Target:                 "target2",
                Market:                 models.Market{
                    Name:                 models.ToPointer("name0"),
                    Identifier:           models.ToPointer("identifier2"),
                    HasTradingIncentive:  models.ToPointer(false),
                    Logo:                 models.ToPointer("logo6"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                Last:                   float64(99.8),
                Volume:                 float64(36.06),
                CostToMoveUpUsd:        models.ToPointer(float64(135)),
                CostToMoveDownUsd:      models.ToPointer(float64(186.48)),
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
                TrustScore:             models.ToPointer("trust_score0"),
                BidAskSpreadPercentage: float64(137.08),
                Timestamp:              "timestamp8",
                LastTradedAt:           "last_traded_at8",
                LastFetchAt:            "last_fetch_at0",
                IsAnomaly:              false,
                IsStale:                false,
                TradeUrl:               "trade_url6",
                TokenInfoUrl:           models.ToPointer("token_info_url2"),
                CoinId:                 "coin_id6",
                TargetCoinId:           "target_coin_id2",
                CoinMcapUsd:            float64(3.12),
                AdditionalProperties:   map[string]interface{}{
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

