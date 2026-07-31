
# Attributes 4

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OhlcvList` | [`[][]float64`](../../doc/models/precision.md) | Required | OHLCV data as [timestamp, open, high, low, close, volume] arrays |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes4 := models.Attributes4{
        OhlcvList:            [][]float64{
            {
                float64(42.08),
                float64(42.09),
                float64(42.1),
            },
            {
                float64(42.08),
                float64(42.09),
                float64(42.1),
            },
            {
                float64(42.08),
                float64(42.09),
                float64(42.1),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

