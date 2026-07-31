
# Data 1

*This model accepts additional fields of type interface{}.*

## Structure

`Data1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DefiMarketCap` | `string` | Required | DeFi market cap |
| `EthMarketCap` | `string` | Required | ETH market cap |
| `DefiToEthRatio` | `string` | Required | DeFi to ETH ratio |
| `TradingVolume24H` | `string` | Required | DeFi trading volume in 24 hours |
| `DefiDominance` | `string` | Required | DeFi dominance percentage |
| `TopCoinName` | `string` | Required | DeFi top coin name |
| `TopCoinDefiDominance` | [`float64`](../../doc/models/precision.md) | Required | DeFi top coin dominance percentage |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data1 := models.Data1{
        DefiMarketCap:        "defi_market_cap4",
        EthMarketCap:         "eth_market_cap8",
        DefiToEthRatio:       "defi_to_eth_ratio8",
        TradingVolume24H:     "trading_volume_24h2",
        DefiDominance:        "defi_dominance6",
        TopCoinName:          "top_coin_name0",
        TopCoinDefiDominance: float64(63),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

