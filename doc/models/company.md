
# Company

*This model accepts additional fields of type interface{}.*

## Structure

`Company`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Company name |
| `Symbol` | `*string` | Required | Company ticker symbol |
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
    company := models.Company{
        Name:                    "name0",
        Symbol:                  models.ToPointer("symbol8"),
        Country:                 "country4",
        TotalHoldings:           float64(136.3),
        TotalEntryValueUsd:      float64(159.56),
        TotalCurrentValueUsd:    float64(219.46),
        PercentageOfTotalSupply: float64(51.3),
        AdditionalProperties:    map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

