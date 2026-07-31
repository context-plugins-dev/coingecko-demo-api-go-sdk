
# Roi

Return on investment

*This model accepts additional fields of type interface{}.*

## Structure

`Roi`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Times` | [`*float64`](../../doc/models/precision.md) | Optional | ROI multiplier |
| `Currency` | `*string` | Optional | ROI currency |
| `Percentage` | [`*float64`](../../doc/models/precision.md) | Optional | ROI percentage |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    roi := models.Roi{
        Times:                models.ToPointer(float64(28.88)),
        Currency:             models.ToPointer("currency0"),
        Percentage:           models.ToPointer(float64(145.98)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

