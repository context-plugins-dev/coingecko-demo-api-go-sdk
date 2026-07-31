
# Category 2

*This model accepts additional fields of type interface{}.*

## Structure

`Category2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int` | Required | Category ID |
| `Name` | `string` | Required | Category name |
| `Top3CoinsImages` | `[]string` | Required | Top 3 coins image URLs in the category |
| `MarketCap1HChange` | [`float64`](../../doc/models/precision.md) | Required | Category market cap 1 hour change |
| `Slug` | `string` | Required | Category web slug |
| `CoinsCount` | `string` | Required | Number of coins in the category |
| `Data` | [`models.Data4`](../../doc/models/data-4.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    category2 := models.Category2{
        Id:                   80,
        Name:                 "name2",
        Top3CoinsImages:      []string{
            "top_3_coins_images4",
            "top_3_coins_images5",
        },
        MarketCap1HChange:    float64(8.98),
        Slug:                 "slug4",
        CoinsCount:           "coins_count6",
        Data:                 models.Data4{
            MarketCap:                    float64(184.2),
            MarketCapBtc:                 float64(21.84),
            TotalVolume:                  float64(14.42),
            TotalVolumeBtc:               float64(197.04),
            MarketCapChangePercentage24H: map[string]float64{
                "key0": float64(226.93),
                "key1": float64(226.94),
                "key2": float64(226.95),
            },
            Sparkline:                    "sparkline8",
            AdditionalProperties:         map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

