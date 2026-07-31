
# Holding Change Percentage

Holding change percentages over different timeframes

*This model accepts additional fields of type interface{}.*

## Structure

`HoldingChangePercentage`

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
    holdingChangePercentage := models.HoldingChangePercentage{
        M7D:                  models.ToPointer(float64(54.1)),
        M14D:                 models.ToPointer(float64(115.62)),
        M30D:                 models.ToPointer(float64(77.84)),
        M90D:                 models.ToPointer(float64(14.9)),
        M1Y:                  models.ToPointer(float64(59.96)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

