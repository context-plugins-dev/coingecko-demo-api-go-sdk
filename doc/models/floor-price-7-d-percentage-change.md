
# Floor Price 7 D Percentage Change

NFT collection floor price 7 days percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`FloorPrice7DPercentageChange`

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
    floorPrice7DPercentageChange := models.FloorPrice7DPercentageChange{
        Usd:                  models.ToPointer(float64(214.64)),
        NativeCurrency:       models.ToPointer(float64(132.84)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

