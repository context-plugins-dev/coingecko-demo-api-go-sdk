
# Included 5

*This model accepts additional fields of type interface{}.*

## Structure

`Included5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `*string` | Optional | - |
| `Type` | `*string` | Optional | - |
| `Attributes` | [`*models.Attributes11`](../../doc/models/attributes-11.md) | Optional | - |
| `Relationships` | [`*models.Relationships4`](../../doc/models/relationships-4.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    included5 := models.Included5{
        Id:                   models.ToPointer("id0"),
        Type:                 models.ToPointer("type0"),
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
    }

}
```

