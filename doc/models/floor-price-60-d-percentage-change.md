
# Floor Price 60 D Percentage Change

NFT collection floor price 60 days percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`FloorPrice60DPercentageChange`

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
    floorPrice60DPercentageChange := models.FloorPrice60DPercentageChange{
        Usd:                  models.ToPointer(float64(114.78)),
        NativeCurrency:       models.ToPointer(float64(59.42)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

