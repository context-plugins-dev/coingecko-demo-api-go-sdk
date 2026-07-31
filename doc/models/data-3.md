
# Data 3

*This model accepts additional fields of type interface{}.*

## Structure

`Data3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FloorPrice` | `string` | Required | NFT collection floor price |
| `FloorPriceInUsd24HPercentageChange` | `string` | Required | NFT collection floor price in USD 24 hours percentage change |
| `H24Volume` | `string` | Required | NFT collection volume in 24 hours |
| `H24AverageSalePrice` | `string` | Required | NFT collection 24 hours average sale price |
| `Sparkline` | `string` | Required | NFT collection sparkline image URL |
| `Content` | [`*models.Content`](../../doc/models/content.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data3 := models.Data3{
        FloorPrice:                         "floor_price8",
        FloorPriceInUsd24HPercentageChange: "floor_price_in_usd_24h_percentage_change0",
        H24Volume:                          "h24_volume8",
        H24AverageSalePrice:                "h24_average_sale_price8",
        Sparkline:                          "sparkline8",
        Content:                            models.ToPointer(models.Content{
            Title:                models.ToPointer("title0"),
            Description:          models.ToPointer("description6"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties:               map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

