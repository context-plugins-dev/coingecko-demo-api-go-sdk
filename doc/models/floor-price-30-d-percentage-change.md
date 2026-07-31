
# Floor Price 30 D Percentage Change

NFT collection floor price 30 days percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`FloorPrice30DPercentageChange`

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
    floorPrice30DPercentageChange := models.FloorPrice30DPercentageChange{
        Usd:                  models.ToPointer(float64(110.32)),
        NativeCurrency:       models.ToPointer(float64(28.52)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

