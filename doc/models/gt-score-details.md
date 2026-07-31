
# Gt Score Details

GeckoTerminal trust score breakdown

*This model accepts additional fields of type interface{}.*

## Structure

`GtScoreDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Pool` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Transaction` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Creation` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Info` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Holders` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    gtScoreDetails := models.GtScoreDetails{
        Pool:                 models.ToPointer(float64(212)),
        Transaction:          models.ToPointer(float64(58.02)),
        Creation:             models.ToPointer(float64(144.72)),
        Info:                 models.ToPointer(float64(125.46)),
        Holders:              models.ToPointer(float64(168)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

