
# Sparkline in 7 D

Sparkline price data for the last 7 days

*This model accepts additional fields of type interface{}.*

## Structure

`SparklineIn7D`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Price` | [`[]float64`](../../doc/models/precision.md) | Optional | Array of price values |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    sparklineIn7D := models.SparklineIn7D{
        Price:                {
            float64(30.38),
            float64(30.37),
            float64(30.36),
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

