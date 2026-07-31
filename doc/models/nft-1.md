
# Nft 1

*This model accepts additional fields of type interface{}.*

## Structure

`Nft1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | NFT collection ID |
| `Name` | `string` | Required | NFT collection name |
| `Symbol` | `string` | Required | NFT collection symbol |
| `Thumb` | `string` | Required | NFT collection thumb image URL |
| `NftContractId` | `int` | Required | NFT contract internal ID |
| `NativeCurrencySymbol` | `string` | Required | NFT collection native currency symbol |
| `FloorPriceInNativeCurrency` | [`float64`](../../doc/models/precision.md) | Required | NFT collection floor price in native currency |
| `FloorPrice24HPercentageChange` | [`float64`](../../doc/models/precision.md) | Required | NFT collection floor price 24 hours percentage change |
| `Data` | [`models.Data3`](../../doc/models/data-3.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    nft1 := models.Nft1{
        Id:                            "id8",
        Name:                          "name8",
        Symbol:                        "symbol0",
        Thumb:                         "thumb6",
        NftContractId:                 162,
        NativeCurrencySymbol:          "native_currency_symbol2",
        FloorPriceInNativeCurrency:    float64(172.18),
        FloorPrice24HPercentageChange: float64(199.7),
        Data:                          models.Data3{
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
        },
        AdditionalProperties:          map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

