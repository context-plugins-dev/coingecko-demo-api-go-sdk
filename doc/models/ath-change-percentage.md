
# Ath Change Percentage

NFT collection all time highs change percentage

*This model accepts additional fields of type interface{}.*

## Structure

`AthChangePercentage`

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
    athChangePercentage := models.AthChangePercentage{
        NativeCurrency:       models.ToPointer(float64(58.72)),
        Usd:                  models.ToPointer(float64(115.48)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

