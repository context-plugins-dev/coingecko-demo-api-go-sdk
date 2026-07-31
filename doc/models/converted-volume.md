
# Converted Volume

Converted trading volume

*This model accepts additional fields of type interface{}.*

## Structure

`ConvertedVolume`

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
    convertedVolume := models.ConvertedVolume{
        Btc:                  models.ToPointer(float64(171.94)),
        Eth:                  models.ToPointer(float64(212.72)),
        Usd:                  models.ToPointer(float64(146.02)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

