
# Meta

*This model accepts additional fields of type interface{}.*

## Structure

`Meta`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Base` | [`*models.Base`](../../doc/models/base.md) | Optional | Base token metadata |
| `Quote` | [`*models.Quote`](../../doc/models/quote.md) | Optional | Quote token metadata |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    meta := models.Meta{
        Base:                 models.ToPointer(models.Base{
            Name:                 models.ToPointer("name6"),
            Symbol:               models.ToPointer("symbol2"),
            CoingeckoCoinId:      models.NewOptional(models.ToPointer("coingecko_coin_id2")),
            Address:              models.ToPointer("address2"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        Quote:                models.ToPointer(models.Quote{
            Name:                 models.ToPointer("name0"),
            Symbol:               models.ToPointer("symbol2"),
            CoingeckoCoinId:      models.NewOptional(models.ToPointer("coingecko_coin_id8")),
            Address:              models.ToPointer("address6"),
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

