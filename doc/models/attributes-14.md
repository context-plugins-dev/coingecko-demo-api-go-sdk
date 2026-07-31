
# Attributes 14

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BaseTokenPriceUsd` | `string` | Required | Base token price in USD |
| `BaseTokenPriceNativeCurrency` | `*string` | Required | Base token price in native currency |
| `QuoteTokenPriceUsd` | `string` | Required | Quote token price in USD |
| `QuoteTokenPriceNativeCurrency` | `*string` | Required | Quote token price in native currency |
| `BaseTokenPriceQuoteToken` | `*string` | Required | Base token price in quote token |
| `QuoteTokenPriceBaseToken` | `*string` | Required | Quote token price in base token |
| `Address` | `string` | Required | Pool contract address |
| `Name` | `string` | Required | Pool name |
| `PoolCreatedAt` | `string` | Required | Pool creation timestamp |
| `FdvUsd` | `*string` | Required | Fully diluted valuation in USD |
| `MarketCapUsd` | `*string` | Required | Market cap in USD |
| `PriceChangePercentage` | [`models.PriceChangePercentage`](../../doc/models/price-change-percentage.md) | Required | Price change percentage over various timeframes |
| `Transactions` | [`models.Transactions`](../../doc/models/transactions.md) | Required | Transaction counts over various timeframes |
| `VolumeUsd` | [`models.VolumeUsd`](../../doc/models/volume-usd.md) | Required | Volume in USD over various timeframes |
| `ReserveInUsd` | `*string` | Required | Total reserve in USD |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes14 := models.Attributes14{
        BaseTokenPriceUsd:             "base_token_price_usd6",
        BaseTokenPriceNativeCurrency:  models.ToPointer("base_token_price_native_currency8"),
        QuoteTokenPriceUsd:            "quote_token_price_usd0",
        QuoteTokenPriceNativeCurrency: models.ToPointer("quote_token_price_native_currency4"),
        BaseTokenPriceQuoteToken:      models.ToPointer("base_token_price_quote_token2"),
        QuoteTokenPriceBaseToken:      models.ToPointer("quote_token_price_base_token8"),
        Address:                       "address2",
        Name:                          "name6",
        PoolCreatedAt:                 "pool_created_at8",
        FdvUsd:                        models.ToPointer("fdv_usd0"),
        MarketCapUsd:                  models.ToPointer("market_cap_usd2"),
        PriceChangePercentage:         models.PriceChangePercentage{
            M5:                   models.ToPointer("m50"),
            M15:                  models.ToPointer("m156"),
            M30:                  models.ToPointer("m306"),
            H1:                   models.ToPointer("h10"),
            H6:                   models.ToPointer("h62"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Transactions:                  models.Transactions{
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
        VolumeUsd:                     models.VolumeUsd{
            M5:                   models.ToPointer("m56"),
            M15:                  models.ToPointer("m150"),
            M30:                  models.ToPointer("m302"),
            H1:                   models.ToPointer("h16"),
            H6:                   models.ToPointer("h68"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        ReserveInUsd:                  models.ToPointer("reserve_in_usd2"),
        AdditionalProperties:          map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

