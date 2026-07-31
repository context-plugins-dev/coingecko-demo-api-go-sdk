
# Nft Data

*This model accepts additional fields of type interface{}.*

## Structure

`NftData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | NFT collection ID |
| `WebSlug` | `string` | Required | NFT collection web slug |
| `ContractAddress` | `string` | Required | NFT collection contract address |
| `AssetPlatformId` | `string` | Required | NFT collection asset platform ID |
| `Name` | `string` | Required | NFT collection name |
| `Symbol` | `string` | Required | NFT collection symbol |
| `Image` | [`models.Image5`](../../doc/models/image-5.md) | Required | NFT collection image URLs |
| `BannerImage` | `string` | Required | NFT collection banner image URL |
| `Description` | `string` | Required | NFT collection description |
| `NativeCurrency` | `string` | Required | NFT collection native currency |
| `NativeCurrencySymbol` | `string` | Required | NFT collection native currency symbol |
| `MarketCapRank` | `*int` | Required | NFT collection market cap rank |
| `FloorPrice` | [`models.FloorPrice`](../../doc/models/floor-price.md) | Required | NFT collection floor price |
| `MarketCap` | [`models.MarketCap`](../../doc/models/market-cap.md) | Required | NFT collection market cap |
| `Volume24H` | [`models.Volume24H`](../../doc/models/volume-24-h.md) | Required | NFT collection volume in 24 hours |
| `FloorPriceInUsd24HPercentageChange` | [`float64`](../../doc/models/precision.md) | Required | NFT collection floor price in USD 24 hours percentage change |
| `FloorPrice24HPercentageChange` | [`models.FloorPrice24HPercentageChange`](../../doc/models/floor-price-24-h-percentage-change.md) | Required | NFT collection floor price 24 hours percentage change |
| `MarketCap24HPercentageChange` | [`models.MarketCap24HPercentageChange`](../../doc/models/market-cap-24-h-percentage-change.md) | Required | NFT collection market cap 24 hours percentage change |
| `Volume24HPercentageChange` | [`models.Volume24HPercentageChange`](../../doc/models/volume-24-h-percentage-change.md) | Required | NFT collection volume in 24 hours percentage change |
| `NumberOfUniqueAddresses` | [`float64`](../../doc/models/precision.md) | Required | Number of unique addresses owning the NFTs |
| `NumberOfUniqueAddresses24HPercentageChange` | [`float64`](../../doc/models/precision.md) | Required | Number of unique addresses 24 hours percentage change |
| `VolumeInUsd24HPercentageChange` | [`float64`](../../doc/models/precision.md) | Required | NFT collection volume in USD 24 hours percentage change |
| `TotalSupply` | [`float64`](../../doc/models/precision.md) | Required | NFT collection total supply |
| `OneDaySales` | [`*float64`](../../doc/models/precision.md) | Required | NFT collection one day sales |
| `OneDaySales24HPercentageChange` | [`float64`](../../doc/models/precision.md) | Required | NFT collection one day sales 24 hours percentage change |
| `OneDayAverageSalePrice` | [`*float64`](../../doc/models/precision.md) | Required | NFT collection one day average sale price |
| `OneDayAverageSalePrice24HPercentageChange` | [`float64`](../../doc/models/precision.md) | Required | NFT collection one day average sale price 24 hours percentage change |
| `Links` | [`models.Links2`](../../doc/models/links-2.md) | Required | NFT collection links |
| `FloorPrice7DPercentageChange` | [`models.FloorPrice7DPercentageChange`](../../doc/models/floor-price-7-d-percentage-change.md) | Required | NFT collection floor price 7 days percentage change |
| `FloorPrice14DPercentageChange` | [`models.FloorPrice14DPercentageChange`](../../doc/models/floor-price-14-d-percentage-change.md) | Required | NFT collection floor price 14 days percentage change |
| `FloorPrice30DPercentageChange` | [`models.FloorPrice30DPercentageChange`](../../doc/models/floor-price-30-d-percentage-change.md) | Required | NFT collection floor price 30 days percentage change |
| `FloorPrice60DPercentageChange` | [`models.FloorPrice60DPercentageChange`](../../doc/models/floor-price-60-d-percentage-change.md) | Required | NFT collection floor price 60 days percentage change |
| `FloorPrice1YPercentageChange` | [`models.FloorPrice1YPercentageChange`](../../doc/models/floor-price-1-y-percentage-change.md) | Required | NFT collection floor price 1 year percentage change |
| `Explorers` | [`[]models.Explorer`](../../doc/models/explorer.md) | Required | NFT collection block explorer links |
| `UserFavoritesCount` | `int` | Required | NFT collection user favorites count |
| `Ath` | [`models.Ath`](../../doc/models/ath.md) | Required | NFT collection all time highs |
| `AthChangePercentage` | [`models.AthChangePercentage`](../../doc/models/ath-change-percentage.md) | Required | NFT collection all time highs change percentage |
| `AthDate` | [`models.AthDate`](../../doc/models/ath-date.md) | Required | NFT collection all time highs date |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "log"
    "time"
    "coinGeckoDemoApi/models"
)

func main() {
    parseTime := func(layout, value string, errCallback func(error)) time.Time {
        dateTime, err := time.Parse(layout, value)
        if err != nil {
            errCallback(err) 
       }
        return dateTime
    }
    nftData := models.NftData{
        Id:                                         "id8",
        WebSlug:                                    "web_slug6",
        ContractAddress:                            "contract_address2",
        AssetPlatformId:                            "asset_platform_id0",
        Name:                                       "name8",
        Symbol:                                     "symbol0",
        Image:                                      models.Image5{
            Small:                models.ToPointer("small0"),
            Small2X:              models.ToPointer("small_2x8"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        BannerImage:                                "banner_image4",
        Description:                                "description8",
        NativeCurrency:                             "native_currency8",
        NativeCurrencySymbol:                       "native_currency_symbol2",
        MarketCapRank:                              models.ToPointer(98),
        FloorPrice:                                 models.FloorPrice{
            NativeCurrency:       models.ToPointer(float64(137.38)),
            Usd:                  models.ToPointer(float64(36.82)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        MarketCap:                                  models.MarketCap{
            NativeCurrency:       models.ToPointer(float64(156.9)),
            Usd:                  models.ToPointer(float64(238.7)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Volume24H:                                  models.Volume24H{
            NativeCurrency:       models.ToPointer(float64(61.38)),
            Usd:                  models.ToPointer(float64(143.18)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        FloorPriceInUsd24HPercentageChange:         float64(65.18),
        FloorPrice24HPercentageChange:              models.FloorPrice24HPercentageChange{
            Usd:                  models.ToPointer(float64(127.92)),
            NativeCurrency:       models.ToPointer(float64(46.12)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        MarketCap24HPercentageChange:               models.MarketCap24HPercentageChange{
            Usd:                  models.ToPointer(float64(49.82)),
            NativeCurrency:       models.ToPointer(float64(224.02)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Volume24HPercentageChange:                  models.Volume24HPercentageChange{
            Usd:                  models.ToPointer(float64(88.54)),
            NativeCurrency:       models.ToPointer(float64(6.74)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        NumberOfUniqueAddresses:                    float64(211.12),
        NumberOfUniqueAddresses24HPercentageChange: float64(116.8),
        VolumeInUsd24HPercentageChange:             float64(28.06),
        TotalSupply:                                float64(0.76),
        OneDaySales:                                models.ToPointer(float64(140.74)),
        OneDaySales24HPercentageChange:             float64(136.9),
        OneDayAverageSalePrice:                     models.ToPointer(float64(110.06)),
        OneDayAverageSalePrice24HPercentageChange:  float64(168.96),
        Links:                                      models.Links2{
            Homepage:             models.ToPointer("homepage0"),
            Twitter:              models.ToPointer("twitter0"),
            Discord:              models.ToPointer("discord4"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        FloorPrice7DPercentageChange:               models.FloorPrice7DPercentageChange{
            Usd:                  models.ToPointer(float64(18.72)),
            NativeCurrency:       models.ToPointer(float64(192.92)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        FloorPrice14DPercentageChange:              models.FloorPrice14DPercentageChange{
            Usd:                  models.ToPointer(float64(39.12)),
            NativeCurrency:       models.ToPointer(float64(213.32)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        FloorPrice30DPercentageChange:              models.FloorPrice30DPercentageChange{
            Usd:                  models.ToPointer(float64(32.38)),
            NativeCurrency:       models.ToPointer(float64(206.58)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        FloorPrice60DPercentageChange:              models.FloorPrice60DPercentageChange{
            Usd:                  models.ToPointer(float64(61.98)),
            NativeCurrency:       models.ToPointer(float64(236.18)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        FloorPrice1YPercentageChange:               models.FloorPrice1YPercentageChange{
            Usd:                  models.ToPointer(float64(92.94)),
            NativeCurrency:       models.ToPointer(float64(11.14)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Explorers:                                  []models.Explorer{
            models.Explorer{
                Name:                 models.ToPointer("name0"),
                Link:                 models.ToPointer("link0"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        UserFavoritesCount:                         110,
        Ath:                                        models.Ath{
            NativeCurrency:       models.ToPointer(float64(47.88)),
            Usd:                  models.ToPointer(float64(129.68)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AthChangePercentage:                        models.AthChangePercentage{
            NativeCurrency:       models.ToPointer(float64(192.22)),
            Usd:                  models.ToPointer(float64(18.02)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AthDate:                                    models.AthDate{
            NativeCurrency:       models.ToPointer(parseTime(time.RFC3339, "2016-03-13T12:52:32.123Z", func(err error) { log.Fatalln(err) })),
            Usd:                  models.ToPointer(parseTime(time.RFC3339, "2016-03-13T12:52:32.123Z", func(err error) { log.Fatalln(err) })),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties:                       map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

