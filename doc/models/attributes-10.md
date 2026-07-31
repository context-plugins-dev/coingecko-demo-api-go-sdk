
# Attributes 10

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BaseTokenPriceUsd` | `*string` | Optional | - |
| `BaseTokenPriceNativeCurrency` | `*string` | Optional | - |
| `QuoteTokenPriceUsd` | `*string` | Optional | - |
| `QuoteTokenPriceNativeCurrency` | `*string` | Optional | - |
| `BaseTokenPriceQuoteToken` | `*string` | Optional | - |
| `QuoteTokenPriceBaseToken` | `*string` | Optional | - |
| `Address` | `*string` | Optional | - |
| `Name` | `*string` | Optional | - |
| `PoolCreatedAt` | `*string` | Optional | - |
| `FdvUsd` | `models.Optional[string]` | Optional | - |
| `MarketCapUsd` | `models.Optional[string]` | Optional | - |
| `PriceChangePercentage` | [`*models.PriceChangePercentage1`](../../doc/models/price-change-percentage-1.md) | Optional | - |
| `Transactions` | [`*models.Transactions1`](../../doc/models/transactions-1.md) | Optional | - |
| `VolumeUsd` | [`*models.VolumeUsd2`](../../doc/models/volume-usd-2.md) | Optional | - |
| `ReserveInUsd` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes10 := models.Attributes10{
        BaseTokenPriceUsd:             models.ToPointer("base_token_price_usd2"),
        BaseTokenPriceNativeCurrency:  models.ToPointer("base_token_price_native_currency4"),
        QuoteTokenPriceUsd:            models.ToPointer("quote_token_price_usd4"),
        QuoteTokenPriceNativeCurrency: models.ToPointer("quote_token_price_native_currency0"),
        BaseTokenPriceQuoteToken:      models.ToPointer("base_token_price_quote_token8"),
        AdditionalProperties:          map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

