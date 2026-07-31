
# Volume 24 H Percentage Change

NFT collection volume in 24 hours percentage change

*This model accepts additional fields of type interface{}.*

## Structure

`Volume24HPercentageChange`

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
    volume24HPercentageChange := models.Volume24HPercentageChange{
        Usd:                  models.ToPointer(float64(130.56)),
        NativeCurrency:       models.ToPointer(float64(48.76)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

