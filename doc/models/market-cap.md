
# Market Cap

NFT collection market cap

*This model accepts additional fields of type interface{}.*

## Structure

`MarketCap`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NativeCurrency` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Usd` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    marketCap := models.MarketCap{
        NativeCurrency:       models.ToPointer(float64(247.56)),
        Usd:                  models.ToPointer(float64(73.36)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

