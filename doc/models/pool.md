
# Pool

*This model accepts additional fields of type interface{}.*

## Structure

`Pool`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`[]models.Data21`](../../doc/models/data-21.md) | Required | - |
| `Included` | [`[]models.Included6`](../../doc/models/included-6.md) | Optional | Included related resources, present when include parameter is specified |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    pool := models.Pool{
        Data:                 []models.Data21{
            models.Data21{
                Id:                   "id0",
                Type:                 "type0",
                Attributes:           models.Attributes12{
                    BaseTokenPriceUsd:               "base_token_price_usd4",
                    BaseTokenPriceNativeCurrency:    models.ToPointer("base_token_price_native_currency6"),
                    QuoteTokenPriceUsd:              "quote_token_price_usd8",
                    QuoteTokenPriceNativeCurrency:   models.ToPointer("quote_token_price_native_currency2"),
                    BaseTokenPriceQuoteToken:        models.ToPointer("base_token_price_quote_token0"),
                    QuoteTokenPriceBaseToken:        models.ToPointer("quote_token_price_base_token6"),
                    Address:                         "address0",
                    Name:                            "name4",
                    PoolCreatedAt:                   "pool_created_at6",
                    FdvUsd:                          models.ToPointer("fdv_usd8"),
                    MarketCapUsd:                    models.ToPointer("market_cap_usd0"),
                    PriceChangePercentage:           models.PriceChangePercentage{
                        M5:                   models.ToPointer("m50"),
                        M15:                  models.ToPointer("m156"),
                        M30:                  models.ToPointer("m306"),
                        H1:                   models.ToPointer("h10"),
                        H6:                   models.ToPointer("h62"),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    },
                    Transactions:                    models.Transactions{
                        M5:                   models.ToPointer(models.M5{
                            Buys:                 models.ToPointer(154),
                            Sells:                models.ToPointer(38),
                            Buyers:               models.ToPointer(224),
                            Sellers:              models.ToPointer(100),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        M15:                  models.ToPointer(models.M5{
                            Buys:                 models.ToPointer(240),
                            Sells:                models.ToPointer(100),
                            Buyers:               models.ToPointer(106),
                            Sellers:              models.ToPointer(38),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        M30:                  models.ToPointer(models.M5{
                            Buys:                 models.ToPointer(172),
                            Sells:                models.ToPointer(32),
                            Buyers:               models.ToPointer(38),
                            Sellers:              models.ToPointer(226),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        H1:                   models.ToPointer(models.H1{
                            Buys:                 models.ToPointer(216),
                            Sells:                models.ToPointer(76),
                            Buyers:               models.ToPointer(82),
                            Sellers:              models.ToPointer(14),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        H6:                   models.ToPointer(models.H1{
                            Buys:                 models.ToPointer(32),
                            Sells:                models.ToPointer(148),
                            Buyers:               models.ToPointer(154),
                            Sellers:              models.ToPointer(170),
                            AdditionalProperties: map[string]interface{}{
                                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                            },
                        }),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    },
                    VolumeUsd:                       models.VolumeUsd{
                        M5:                   models.ToPointer("m56"),
                        M15:                  models.ToPointer("m150"),
                        M30:                  models.ToPointer("m302"),
                        H1:                   models.ToPointer("h16"),
                        H6:                   models.ToPointer("h68"),
                        AdditionalProperties: map[string]interface{}{
                            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                        },
                    },
                    ReserveInUsd:                    models.ToPointer("reserve_in_usd0"),
                    TokenPriceUsd:                   models.ToPointer("token_price_usd2"),
                    SentimentVotePositivePercentage: models.ToPointer(float64(60.36)),
                    SentimentVoteNegativePercentage: models.ToPointer(float64(189.9)),
                    CommunitySusReport:              models.ToPointer(82),
                    AdditionalProperties:            map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                Relationships:        models.Relationships6{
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
                    Network:              models.ToPointer(models.Network{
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
                },
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        Included:             []models.Included6{
            models.Included6{
                Id:                   models.ToPointer("id2"),
                Type:                 models.ToPointer("type8"),
                Attributes:           models.ToPointer(models.Attributes13{
                    Address:                  models.ToPointer("address0"),
                    Name:                     models.ToPointer("name4"),
                    Symbol:                   models.ToPointer("symbol6"),
                    Decimals:                 models.ToPointer(220),
                    ImageUrl:                 models.NewOptional(models.ToPointer("image_url0")),
                    AdditionalProperties:     map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            models.Included6{
                Id:                   models.ToPointer("id2"),
                Type:                 models.ToPointer("type8"),
                Attributes:           models.ToPointer(models.Attributes13{
                    Address:                  models.ToPointer("address0"),
                    Name:                     models.ToPointer("name4"),
                    Symbol:                   models.ToPointer("symbol6"),
                    Decimals:                 models.ToPointer(220),
                    ImageUrl:                 models.NewOptional(models.ToPointer("image_url0")),
                    AdditionalProperties:     map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            models.Included6{
                Id:                   models.ToPointer("id2"),
                Type:                 models.ToPointer("type8"),
                Attributes:           models.ToPointer(models.Attributes13{
                    Address:                  models.ToPointer("address0"),
                    Name:                     models.ToPointer("name4"),
                    Symbol:                   models.ToPointer("symbol6"),
                    Decimals:                 models.ToPointer(220),
                    ImageUrl:                 models.NewOptional(models.ToPointer("image_url0")),
                    AdditionalProperties:     map[string]interface{}{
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

