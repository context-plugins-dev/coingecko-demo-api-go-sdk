
# Market Cap 24 H Percentage Change

NFT collection market cap 24 hours percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`MarketCap24HPercentageChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Usd` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `NativeCurrency` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    marketCap24HPercentageChange := models.MarketCap24HPercentageChange{
        Usd:                  models.ToPointer(float64(97.68)),
        NativeCurrency:       models.ToPointer(float64(15.88)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

