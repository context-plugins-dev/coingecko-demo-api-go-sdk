
# Global De Fi

*This model accepts additional fields of type interface{}.*

## Structure

`GlobalDeFi`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`models.Data1`](../../doc/models/data-1.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    globalDeFi := models.GlobalDeFi{
        Data:                 models.Data1{
            DefiMarketCap:        "defi_market_cap0",
            EthMarketCap:         "eth_market_cap4",
            DefiToEthRatio:       "defi_to_eth_ratio4",
            TradingVolume24H:     "trading_volume_24h4",
            DefiDominance:        "defi_dominance2",
            TopCoinName:          "top_coin_name6",
            TopCoinDefiDominance: float64(222.16),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

