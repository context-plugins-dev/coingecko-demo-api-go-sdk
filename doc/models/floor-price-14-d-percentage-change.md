
# Floor Price 14 D Percentage Change

NFT collection floor price 14 days percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`FloorPrice14DPercentageChange`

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
    floorPrice14DPercentageChange := models.FloorPrice14DPercentageChange{
        Usd:                  models.ToPointer(float64(13.44)),
        NativeCurrency:       models.ToPointer(float64(187.64)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

