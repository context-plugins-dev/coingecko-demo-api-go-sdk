
# Converted Last 1

Ticker converted last price

*This model accepts additional fields of type interface{}.*

## Structure

`ConvertedLast1`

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
    convertedLast1 := models.ConvertedLast1{
        Btc:                  models.ToPointer(float64(118.18)),
        Eth:                  models.ToPointer(float64(158.96)),
        Usd:                  models.ToPointer(float64(92.26)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

