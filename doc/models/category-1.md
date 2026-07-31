
# Category 1

*This model accepts additional fields of type interface{}.*

## Structure

`Category1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Category ID |
| `Name` | `string` | Required | Category name |
| `MarketCap` | [`float64`](../../doc/models/precision.md) | Required | Category market cap |
| `MarketCapChange24H` | [`float64`](../../doc/models/precision.md) | Required | Category market cap change in 24 hours |
| `Content` | `string` | Required | Category description |
| `Top3CoinsId` | `[]string` | Required | IDs of top 3 coins in the category |
| `Top3Coins` | `[]string` | Required | Image URLs of top 3 coins in the category |
| `Volume24H` | [`float64`](../../doc/models/precision.md) | Required | Category trading volume in 24 hours |
| `UpdatedAt` | `string` | Required | Category last updated timestamp |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    category1 := models.Category1{
        Id:                   "id0",
        Name:                 "name0",
        MarketCap:            float64(53.1),
        MarketCapChange24H:   float64(136.34),
        Content:              "content4",
        Top3CoinsId:          []string{
            "top_3_coins_id2",
            "top_3_coins_id3",
        },
        Top3Coins:            []string{
            "top_3_coins9",
        },
        Volume24H:            float64(213.58),
        UpdatedAt:            "updated_at4",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

