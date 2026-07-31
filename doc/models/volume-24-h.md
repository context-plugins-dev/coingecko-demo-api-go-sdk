
# Volume 24 H

NFT collection volume in 24 hours

*This model accepts additional fields of type interface{}.*

## Structure

`Volume24H`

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
    volume24H := models.Volume24H{
        NativeCurrency:       models.ToPointer(float64(79.68)),
        Usd:                  models.ToPointer(float64(161.48)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

