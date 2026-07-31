
# Attributes 11

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes11`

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
| `TokenPriceUsd` | `*string` | Optional | - |
| `FdvUsd` | `models.Optional[string]` | Optional | - |
| `MarketCapUsd` | `models.Optional[string]` | Optional | - |
| `PriceChangePercentage` | [`*models.PriceChangePercentage1`](../../doc/models/price-change-percentage-1.md) | Optional | - |
| `Transactions` | [`*models.Transactions1`](../../doc/models/transactions-1.md) | Optional | - |
| `VolumeUsd` | [`*models.VolumeUsd2`](../../doc/models/volume-usd-2.md) | Optional | - |
| `ReserveInUsd` | `*string` | Optional | - |
| `LastTradeTimestamp` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes11 := models.Attributes11{
        BaseTokenPriceUsd:             models.ToPointer("base_token_price_usd0"),
        BaseTokenPriceNativeCurrency:  models.ToPointer("base_token_price_native_currency2"),
        QuoteTokenPriceUsd:            models.ToPointer("quote_token_price_usd4"),
        QuoteTokenPriceNativeCurrency: models.ToPointer("quote_token_price_native_currency8"),
        BaseTokenPriceQuoteToken:      models.ToPointer("base_token_price_quote_token6"),
        AdditionalProperties:          map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

