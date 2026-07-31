
# Floor Price

NFT collection floor price

*This model accepts additional fields of type interface{}.*

## Structure

`FloorPrice`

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
    floorPrice := models.FloorPrice{
        NativeCurrency:       models.ToPointer(float64(51.6)),
        Usd:                  models.ToPointer(float64(133.4)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

