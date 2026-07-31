
# Onchain Simple Price

*This model accepts additional fields of type interface{}.*

## Structure

`OnchainSimplePrice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`models.Data31`](../../doc/models/data-31.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    onchainSimplePrice := models.OnchainSimplePrice{
        Data:                 models.Data31{
            Id:                   "id0",
            Type:                 "type0",
            Attributes:           models.Attributes16{
                TokenPrices:              map[string]string{
                    "key0": "token_prices3",
                    "key1": "token_prices4",
                    "key2": "token_prices5",
                },
                MarketCapUsd:             map[string]string{
                    "key0": "market_cap_usd8",
                    "key1": "market_cap_usd9",
                },
                H24VolumeUsd:             map[string]string{
                    "key0": "h24_volume_usd3",
                },
                H24PriceChangePercentage: map[string]string{
                    "key0": "h24_price_change_percentage4",
                    "key1": "h24_price_change_percentage3",
                    "key2": "h24_price_change_percentage2",
                },
                TotalReserveInUsd:        map[string]string{
                    "key0": "total_reserve_in_usd4",
                },
                LastTradeTimestamp:       map[string]string{
                    "key0": "last_trade_timestamp4",
                    "key1": "last_trade_timestamp5",
                },
                AdditionalProperties:     map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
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

