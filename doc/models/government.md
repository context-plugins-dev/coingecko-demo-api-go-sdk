
# Government

*This model accepts additional fields of type interface{}.*

## Structure

`Government`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Government name |
| `Symbol` | `*string` | Required | Government ticker symbol |
| `Country` | `string` | Required | Country code |
| `TotalHoldings` | [`float64`](../../doc/models/precision.md) | Required | Total crypto holdings |
| `TotalEntryValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Total entry value in USD |
| `TotalCurrentValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Total current value of crypto holdings in USD |
| `PercentageOfTotalSupply` | [`float64`](../../doc/models/precision.md) | Required | Percentage of total crypto supply |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    government := models.Government{
        Name:                    "name0",
        Symbol:                  models.ToPointer("symbol2"),
        Country:                 "country4",
        TotalHoldings:           float64(72.4),
        TotalEntryValueUsd:      float64(112.26),
        TotalCurrentValueUsd:    float64(10.76),
        PercentageOfTotalSupply: float64(4),
        AdditionalProperties:    map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

