
# Converted Last

Converted last price

*This model accepts additional fields of type interface{}.*

## Structure

`ConvertedLast`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Btc` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Eth` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Usd` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    convertedLast := models.ConvertedLast{
        Btc:                  models.ToPointer(float64(150.76)),
        Eth:                  models.ToPointer(float64(191.54)),
        Usd:                  models.ToPointer(float64(124.84)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

