
# Floor Price 1 Y Percentage Change

NFT collection floor price 1 year percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`FloorPrice1YPercentageChange`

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
    floorPrice1YPercentageChange := models.FloorPrice1YPercentageChange{
        Usd:                  models.ToPointer(float64(16.02)),
        NativeCurrency:       models.ToPointer(float64(190.22)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

