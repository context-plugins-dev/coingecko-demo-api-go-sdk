
# Token Data

*This model accepts additional fields of type interface{}.*

## Structure

`TokenData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`models.TokenItem`](../../doc/models/token-item.md) | Required | - |
| `Included` | [`[]models.Included5`](../../doc/models/included-5.md) | Optional | Included top pool data, present when include=top_pools is specified |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    tokenData := models.TokenData{
        Data:                 models.TokenItem{
            Id:                   "id0",
            Type:                 "type0",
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
        },
        Included:             []models.Included5{
            models.Included5{
                Id:                   models.ToPointer("id2"),
                Type:                 models.ToPointer("type8"),
                Attributes:           models.ToPointer(models.Attributes11{
                    BaseTokenPriceUsd:             models.ToPointer("base_token_price_usd4"),
                    BaseTokenPriceNativeCurrency:  models.ToPointer("base_token_price_native_currency6"),
                    QuoteTokenPriceUsd:            models.ToPointer("quote_token_price_usd8"),
                    QuoteTokenPriceNativeCurrency: models.ToPointer("quote_token_price_native_currency2"),
                    BaseTokenPriceQuoteToken:      models.ToPointer("base_token_price_quote_token0"),
                    AdditionalProperties:          map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                Relationships:        models.ToPointer(models.Relationships4{
                    BaseToken:            models.ToPointer(models.BaseToken{
                        Data:                 models.ToPointer(models.Data5{
                            Id:                   models.ToPointer("id0"),
                            Type:                 models.ToPointer("type0"),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    }),
                    QuoteToken:           models.ToPointer(models.QuoteToken{
                        Data:                 models.ToPointer(models.Data5{
                            Id:                   models.ToPointer("id0"),
                            Type:                 models.ToPointer("type0"),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    }),
                    Dex:                  models.ToPointer(models.Dex{
                        Data:                 models.ToPointer(models.Data5{
                            Id:                   models.ToPointer("id0"),
                            Type:                 models.ToPointer("type0"),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    }),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            models.Included5{
                Id:                   models.ToPointer("id2"),
                Type:                 models.ToPointer("type8"),
                Attributes:           models.ToPointer(models.Attributes11{
                    BaseTokenPriceUsd:             models.ToPointer("base_token_price_usd4"),
                    BaseTokenPriceNativeCurrency:  models.ToPointer("base_token_price_native_currency6"),
                    QuoteTokenPriceUsd:            models.ToPointer("quote_token_price_usd8"),
                    QuoteTokenPriceNativeCurrency: models.ToPointer("quote_token_price_native_currency2"),
                    BaseTokenPriceQuoteToken:      models.ToPointer("base_token_price_quote_token0"),
                    AdditionalProperties:          map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                Relationships:        models.ToPointer(models.Relationships4{
                    BaseToken:            models.ToPointer(models.BaseToken{
                        Data:                 models.ToPointer(models.Data5{
                            Id:                   models.ToPointer("id0"),
                            Type:                 models.ToPointer("type0"),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    }),
                    QuoteToken:           models.ToPointer(models.QuoteToken{
                        Data:                 models.ToPointer(models.Data5{
                            Id:                   models.ToPointer("id0"),
                            Type:                 models.ToPointer("type0"),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    }),
                    Dex:                  models.ToPointer(models.Dex{
                        Data:                 models.ToPointer(models.Data5{
                            Id:                   models.ToPointer("id0"),
                            Type:                 models.ToPointer("type0"),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    }),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                AdditionalProperties: map[string]interface{}{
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

