
# Holding Amount Change

Holding amount changes over different timeframes

*This model accepts additional fields of type interface{}.*

## Structure

`HoldingAmountChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `M7D` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `M14D` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `M30D` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `M90D` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `M1Y` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Ytd` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    holdingAmountChange := models.HoldingAmountChange{
        M7D:                  models.ToPointer(float64(194.58)),
        M14D:                 models.ToPointer(float64(0.1)),
        M30D:                 models.ToPointer(float64(37.68)),
        M90D:                 models.ToPointer(float64(130.42)),
        M1Y:                  models.ToPointer(float64(55.56)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

