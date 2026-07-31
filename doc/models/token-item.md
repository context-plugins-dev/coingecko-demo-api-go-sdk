
# Token Item

*This model accepts additional fields of type interface{}.*

## Structure

`TokenItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Token identifier |
| `Type` | `string` | Required | Resource type |
| `Attributes` | [`models.Attributes9`](../../doc/models/attributes-9.md) | Required | - |
| `Relationships` | [`models.Relationships3`](../../doc/models/relationships-3.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    tokenItem := models.TokenItem{
        Id:                   "id8",
        Type:                 "type2",
        Attributes:           models.Attributes9{
            Address:               "address0",
            Name:                  "name4",
            Symbol:                "symbol6",
            Decimals:              220,
            ImageUrl:              models.ToPointer("image_url0"),
            CoingeckoCoinId:       models.ToPointer("coingecko_coin_id4"),
            TotalSupply:           "total_supply2",
            NormalizedTotalSupply: "normalized_total_supply4",
            PriceUsd:              models.ToPointer("price_usd8"),
            FdvUsd:                models.ToPointer("fdv_usd8"),
            TotalReserveInUsd:     "total_reserve_in_usd4",
            VolumeUsd:             models.VolumeUsd1{
                H24:                  models.ToPointer("h242"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            MarketCapUsd:          models.ToPointer("market_cap_usd0"),
            LastTradeTimestamp:    models.ToPointer("last_trade_timestamp4"),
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
        },
        Relationships:        models.Relationships3{
            TopPools:             models.ToPointer(models.TopPools{
                Data:                 []models.Data5{
                    models.Data5{
                        Id:                   models.ToPointer("id0"),
                        Type:                 models.ToPointer("type0"),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    },
                    models.Data5{
                        Id:                   models.ToPointer("id0"),
                        Type:                 models.ToPointer("type0"),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    },
                },
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            }),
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

