
# Ticker 1

*This model accepts additional fields of type interface{}.*

## Structure

`Ticker1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Base` | `*string` | Optional | Ticker base currency |
| `Target` | `*string` | Optional | Ticker target currency |
| `Market` | [`*models.Market1`](../../doc/models/market-1.md) | Optional | Ticker exchange |
| `Last` | [`*float64`](../../doc/models/precision.md) | Optional | Ticker last price |
| `Volume` | [`*float64`](../../doc/models/precision.md) | Optional | Ticker volume |
| `ConvertedLast` | [`*models.ConvertedLast1`](../../doc/models/converted-last-1.md) | Optional | Ticker converted last price |
| `ConvertedVolume` | [`*models.ConvertedVolume1`](../../doc/models/converted-volume-1.md) | Optional | Ticker converted volume |
| `TrustScore` | `models.Optional[string]` | Optional | Ticker trust score |
| `BidAskSpreadPercentage` | [`*float64`](../../doc/models/precision.md) | Optional | Ticker bid-ask spread percentage |
| `Timestamp` | `*string` | Optional | Ticker timestamp |
| `LastTradedAt` | `*string` | Optional | Ticker last traded timestamp |
| `LastFetchAt` | `*string` | Optional | Ticker last fetch timestamp |
| `IsAnomaly` | `*bool` | Optional | Ticker anomaly |
| `IsStale` | `*bool` | Optional | Ticker stale |
| `TradeUrl` | `*string` | Optional | Ticker trade URL |
| `TokenInfoUrl` | `models.Optional[string]` | Optional | Ticker token info URL |
| `CoinId` | `*string` | Optional | Ticker base currency coin ID |
| `TargetCoinId` | `*string` | Optional | Ticker target currency coin ID |
| `CoinMcapUsd` | [`*float64`](../../doc/models/precision.md) | Optional | Market cap in USD |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    ticker1 := models.Ticker1{
        Base:                   models.ToPointer("base0"),
        Target:                 models.ToPointer("target8"),
        Market:                 models.ToPointer(models.Market1{
            Name:                 models.ToPointer("name0"),
            Identifier:           models.ToPointer("identifier2"),
            HasTradingIncentive:  models.ToPointer(false),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        Last:                   models.ToPointer(float64(153.56)),
        Volume:                 models.ToPointer(float64(238.3)),
        AdditionalProperties:   map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

