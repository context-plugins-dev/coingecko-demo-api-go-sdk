
# Attributes 16

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TokenPrices` | `map[string]string` | Required | Token prices keyed by contract address |
| `MarketCapUsd` | `map[string]string` | Optional | Market cap in USD keyed by contract address |
| `H24VolumeUsd` | `map[string]string` | Optional | 24hr volume in USD keyed by contract address |
| `H24PriceChangePercentage` | `map[string]string` | Optional | 24hr price change percentage keyed by contract address |
| `TotalReserveInUsd` | `map[string]string` | Optional | Total reserve in USD keyed by contract address |
| `LastTradeTimestamp` | `map[string]string` | Optional | Last trade timestamp keyed by contract address |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes16 := models.Attributes16{
        TokenPrices:              map[string]string{
            "key0": "token_prices1",
        },
        MarketCapUsd:             map[string]string{
            "key0": "market_cap_usd2",
            "key1": "market_cap_usd3",
            "key2": "market_cap_usd4",
        },
        H24VolumeUsd:             map[string]string{
            "key0": "h24_volume_usd7",
            "key1": "h24_volume_usd8",
        },
        H24PriceChangePercentage: map[string]string{
            "key0": "h24_price_change_percentage8",
        },
        TotalReserveInUsd:        map[string]string{
            "key0": "total_reserve_in_usd8",
            "key1": "total_reserve_in_usd9",
        },
        LastTradeTimestamp:       map[string]string{
            "key0": "last_trade_timestamp8",
            "key1": "last_trade_timestamp9",
            "key2": "last_trade_timestamp0",
        },
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

