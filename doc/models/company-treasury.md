
# Company Treasury

*This model accepts additional fields of type interface{}.*

## Structure

`CompanyTreasury`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalHoldings` | [`float64`](../../doc/models/precision.md) | Required | Total crypto holdings |
| `TotalValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Total crypto holdings value in USD |
| `MarketCapDominance` | [`float64`](../../doc/models/precision.md) | Required | Market cap dominance percentage |
| `Companies` | [`[]models.Company`](../../doc/models/company.md) | Required | List of companies holding crypto |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    companyTreasury := models.CompanyTreasury{
        TotalHoldings:        float64(40.56),
        TotalValueUsd:        float64(139.92),
        MarketCapDominance:   float64(37.76),
        Companies:            []models.Company{
            models.Company{
                Name:                    "name2",
                Symbol:                  models.ToPointer("symbol4"),
                Country:                 "country6",
                TotalHoldings:           float64(92.32),
                TotalEntryValueUsd:      float64(132.18),
                TotalCurrentValueUsd:    float64(9.16),
                PercentageOfTotalSupply: float64(23.92),
                AdditionalProperties:    map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

