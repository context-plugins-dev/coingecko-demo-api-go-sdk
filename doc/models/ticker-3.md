
# Ticker 3

*This model accepts additional fields of type interface{}.*

## Structure

`Ticker3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Base` | `*string` | Optional | Ticker base currency |
| `Target` | `*string` | Optional | Ticker target currency |
| `Market` | [`*models.Market3`](../../doc/models/market-3.md) | Optional | Exchange information |
| `Last` | [`*float64`](../../doc/models/precision.md) | Optional | Last price |
| `Volume` | [`*float64`](../../doc/models/precision.md) | Optional | Trading volume |
| `ConvertedLast` | [`*models.ConvertedLast`](../../doc/models/converted-last.md) | Optional | Converted last price |
| `ConvertedVolume` | [`*models.ConvertedVolume`](../../doc/models/converted-volume.md) | Optional | Converted trading volume |
| `TrustScore` | `models.Optional[string]` | Optional | Trust score |
| `BidAskSpreadPercentage` | [`*float64`](../../doc/models/precision.md) | Optional | Bid-ask spread percentage |
| `Timestamp` | `*string` | Optional | Ticker timestamp |
| `LastTradedAt` | `*string` | Optional | Last traded timestamp |
| `LastFetchAt` | `*string` | Optional | Last fetch timestamp |
| `IsAnomaly` | `*bool` | Optional | Whether ticker is anomalous |
| `IsStale` | `*bool` | Optional | Whether ticker is stale |
| `TradeUrl` | `*string` | Optional | Trade URL |
| `TokenInfoUrl` | `models.Optional[string]` | Optional | Token info URL |
| `CoinId` | `*string` | Optional | Base currency coin ID |
| `TargetCoinId` | `*string` | Optional | Target currency coin ID |
| `CoinMcapUsd` | [`*float64`](../../doc/models/precision.md) | Optional | Coin market cap in USD |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    ticker3 := models.Ticker3{
        Base:                   models.ToPointer("base6"),
        Target:                 models.ToPointer("target8"),
        Market:                 models.ToPointer(models.Market3{
            Name:                 models.ToPointer("name0"),
            Identifier:           models.ToPointer("identifier2"),
            HasTradingIncentive:  models.ToPointer(false),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        Last:                   models.ToPointer(float64(154.6)),
        Volume:                 models.ToPointer(float64(34.46)),
        AdditionalProperties:   map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

