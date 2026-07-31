
# Attributes 9

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `string` | Required | Token contract address |
| `Name` | `string` | Required | Token name |
| `Symbol` | `string` | Required | Token symbol |
| `Decimals` | `int` | Required | Token decimals |
| `ImageUrl` | `*string` | Required | Token image URL |
| `CoingeckoCoinId` | `*string` | Required | CoinGecko coin ID |
| `TotalSupply` | `string` | Required | Token total supply |
| `NormalizedTotalSupply` | `string` | Required | Normalized token total supply |
| `PriceUsd` | `*string` | Required | Token price in USD |
| `FdvUsd` | `*string` | Required | Fully diluted valuation in USD |
| `TotalReserveInUsd` | `string` | Required | Total reserve in USD across all pools |
| `VolumeUsd` | [`models.VolumeUsd1`](../../doc/models/volume-usd-1.md) | Required | Volume in USD |
| `MarketCapUsd` | `*string` | Required | Market cap in USD |
| `LastTradeTimestamp` | `*string` | Optional | Last trade timestamp in UNIX |
| `LaunchpadDetails` | [`*models.LaunchpadDetails`](../../doc/models/launchpad-details.md) | Optional | Launchpad details for pump-style tokens |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes9 := models.Attributes9{
        Address:               "address6",
        Name:                  "name0",
        Symbol:                "symbol8",
        Decimals:              12,
        ImageUrl:              models.ToPointer("image_url6"),
        CoingeckoCoinId:       models.ToPointer("coingecko_coin_id8"),
        TotalSupply:           "total_supply2",
        NormalizedTotalSupply: "normalized_total_supply0",
        PriceUsd:              models.ToPointer("price_usd4"),
        FdvUsd:                models.ToPointer("fdv_usd4"),
        TotalReserveInUsd:     "total_reserve_in_usd0",
        VolumeUsd:             models.VolumeUsd1{
            H24:                  models.ToPointer("h242"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        MarketCapUsd:          models.ToPointer("market_cap_usd6"),
        LastTradeTimestamp:    models.ToPointer("last_trade_timestamp0"),
        LaunchpadDetails:      models.ToPointer(models.LaunchpadDetails{
            GraduationPercentage:           models.ToPointer(float64(93.02)),
            Completed:                      models.ToPointer(false),
            CompletedAt:                    models.NewOptional(models.ToPointer("completed_at4")),
            MigratedDestinationPoolAddress: models.NewOptional(models.ToPointer("migrated_destination_pool_address8")),
            AdditionalProperties:           map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties:  map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

