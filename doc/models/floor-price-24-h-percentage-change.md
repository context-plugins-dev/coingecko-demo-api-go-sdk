
# Floor Price 24 H Percentage Change

NFT collection floor price 24 hours percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`FloorPrice24HPercentageChange`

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
    floorPrice24HPercentageChange := models.FloorPrice24HPercentageChange{
        Usd:                  models.ToPointer(float64(162.94)),
        NativeCurrency:       models.ToPointer(float64(81.14)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

