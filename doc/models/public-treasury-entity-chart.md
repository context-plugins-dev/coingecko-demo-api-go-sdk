
# Public Treasury Entity Chart

*This model accepts additional fields of type interface{}.*

## Structure

`PublicTreasuryEntityChart`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Holdings` | [`[][]float64`](../../doc/models/precision.md) | Required | Historical holdings data as [timestamp, amount] pairs |
| `HoldingValueInUsd` | [`[][]float64`](../../doc/models/precision.md) | Required | Historical holdings value in USD as [timestamp, value_usd] pairs |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    publicTreasuryEntityChart := models.PublicTreasuryEntityChart{
        Holdings:             [][]float64{
            {
                float64(123.94),
            },
        },
        HoldingValueInUsd:    [][]float64{
            {
                float64(140.7),
                float64(140.69),
                float64(140.68),
            },
            {
                float64(140.7),
                float64(140.69),
                float64(140.68),
            },
            {
                float64(140.7),
                float64(140.69),
                float64(140.68),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

