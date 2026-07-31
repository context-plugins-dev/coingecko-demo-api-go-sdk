
# Converted Volume 1

Ticker converted volume

*This model accepts additional fields of type interface{}.*

## Structure

`ConvertedVolume1`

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
    convertedVolume1 := models.ConvertedVolume1{
        Btc:                  models.ToPointer(float64(9.9)),
        Eth:                  models.ToPointer(float64(50.68)),
        Usd:                  models.ToPointer(float64(239.98)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

