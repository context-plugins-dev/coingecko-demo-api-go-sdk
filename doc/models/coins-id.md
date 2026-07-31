
# Coins Id

*This model accepts additional fields of type interface{}.*

## Structure

`CoinsId`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Coin ID |
| `Symbol` | `string` | Required | Coin symbol |
| `Name` | `string` | Required | Coin name |
| `WebSlug` | `string` | Required | Coin web slug |
| `AssetPlatformId` | `*string` | Required | Coin asset platform ID |
| `Platforms` | `map[string]string` | Required | Coin asset platform and contract address |
| `DetailPlatforms` | [`map[string]models.DetailPlatforms1`](../../doc/models/detail-platforms-1.md) | Required | Detailed coin asset platform and contract address |
| `BlockTimeInMinutes` | [`float64`](../../doc/models/precision.md) | Required | Blockchain block time in minutes |
| `HashingAlgorithm` | `*string` | Required | Blockchain hashing algorithm |
| `Categories` | `[]string` | Required | Coin categories |
| `CategoriesDetails` | [`[]models.CategoriesDetail`](../../doc/models/categories-detail.md) | Optional | Detailed coin categories |
| `PreviewListing` | `bool` | Required | Preview listing coin |
| `PublicNotice` | `*string` | Required | Public notice |
| `AdditionalNotices` | `[]string` | Required | Additional notices |
| `HasSupplyBreakdown` | `bool` | Required | Whether detailed supply breakdown data is available via /coins/supply_breakdown |
| `Localization` | `map[string]string` | Optional | Coin name localization |
| `Description` | `map[string]string` | Required | Coin description |
| `Links` | [`models.Links`](../../doc/models/links.md) | Required | Links |
| `Image` | [`models.Image1`](../../doc/models/image-1.md) | Required | Coin image URL |
| `CountryOrigin` | `string` | Required | Country of origin |
| `GenesisDate` | `*string` | Required | Genesis date |
| `SentimentVotesUpPercentage` | [`*float64`](../../doc/models/precision.md) | Required | Sentiment votes up percentage |
| `SentimentVotesDownPercentage` | [`*float64`](../../doc/models/precision.md) | Required | Sentiment votes down percentage |
| `IcoData` | [`models.Optional[models.IcoData]`](../../doc/models/ico-data.md) | Optional | ICO data |
| `WatchlistPortfolioUsers` | [`float64`](../../doc/models/precision.md) | Required | Number of users watching this coin in portfolio |
| `MarketCapRank` | `*int` | Required | Market cap rank |
| `MarketCapRankWithRehypothecated` | `*int` | Required | Market cap rank including rehypothecated tokens |
| `MarketData` | [`*models.MarketData1`](../../doc/models/market-data-1.md) | Optional | Market data |
| `CommunityData` | [`*models.CommunityData1`](../../doc/models/community-data-1.md) | Optional | Community data |
| `DeveloperData` | [`*models.DeveloperData1`](../../doc/models/developer-data-1.md) | Optional | Developer data |
| `StatusUpdates` | [`[]models.StatusUpdate`](../../doc/models/status-update.md) | Required | Status updates |
| `LastUpdated` | `string` | Required | Last updated timestamp |
| `Tickers` | [`[]models.Ticker1`](../../doc/models/ticker-1.md) | Optional | Tickers |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    coinsId := models.CoinsId{
        Id:                              "id0",
        Symbol:                          "symbol2",
        Name:                            "name0",
        WebSlug:                         "web_slug2",
        AssetPlatformId:                 models.ToPointer("asset_platform_id2"),
        Platforms:                       map[string]string{
            "key0": "platforms5",
            "key1": "platforms4",
        },
        DetailPlatforms:                 map[string]models.DetailPlatforms1{
            "key0": models.DetailPlatforms1{
                DecimalPlace:         models.NewOptional(models.ToPointer(250)),
                ContractAddress:      models.ToPointer("contract_address4"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        BlockTimeInMinutes:              float64(151.42),
        HashingAlgorithm:                models.ToPointer("hashing_algorithm8"),
        Categories:                      []string{
            "categories6",
            "categories5",
        },
        CategoriesDetails:               []models.CategoriesDetail{
            models.CategoriesDetail{
                Id:                   models.ToPointer("id4"),
                Name:                 models.ToPointer("name4"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            models.CategoriesDetail{
                Id:                   models.ToPointer("id4"),
                Name:                 models.ToPointer("name4"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            models.CategoriesDetail{
                Id:                   models.ToPointer("id4"),
                Name:                 models.ToPointer("name4"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        PreviewListing:                  false,
        PublicNotice:                    models.ToPointer("public_notice0"),
        AdditionalNotices:               []string{
            "additional_notices5",
        },
        HasSupplyBreakdown:              false,
        Localization:                    map[string]string{
            "key0": "localization2",
            "key1": "localization3",
            "key2": "localization4",
        },
        Description:                     map[string]string{
            "key0": "description5",
            "key1": "description6",
            "key2": "description7",
        },
        Links:                           models.Links{
            Homepage:                    []string{
                "homepage8",
                "homepage9",
                "homepage0",
            },
            Whitepaper:                  models.ToPointer("whitepaper2"),
            BlockchainSite:              []string{
                "blockchain_site1",
                "blockchain_site2",
                "blockchain_site3",
            },
            OfficialForumUrl:            []string{
                "official_forum_url8",
                "official_forum_url9",
            },
            ChatUrl:                     []string{
                "chat_url2",
            },
            AdditionalProperties:        map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Image:                           models.Image1{
            Thumb:                models.ToPointer("thumb4"),
            Small:                models.ToPointer("small0"),
            Large:                models.ToPointer("large8"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        CountryOrigin:                   "country_origin0",
        GenesisDate:                     models.ToPointer("genesis_date4"),
        SentimentVotesUpPercentage:      models.ToPointer(float64(21.42)),
        SentimentVotesDownPercentage:    models.ToPointer(float64(95.84)),
        IcoData:                         models.NewOptional(models.ToPointer(models.IcoData{
            IcoStartDate:            models.ToPointer("ico_start_date8"),
            IcoEndDate:              models.ToPointer("ico_end_date0"),
            ShortDesc:               models.ToPointer("short_desc8"),
            Description:             models.ToPointer("description6"),
            Links:                   map[string]string{
                "key0": "links2",
                "key1": "links3",
            },
            AdditionalProperties:    map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        })),
        WatchlistPortfolioUsers:         float64(254.08),
        MarketCapRank:                   models.ToPointer(208),
        MarketCapRankWithRehypothecated: models.ToPointer(196),
        MarketData:                      models.ToPointer(models.MarketData1{
            CurrentPrice:                           map[string]float64{
                "key0": float64(235.13),
                "key1": float64(235.14),
            },
            TotalValueLocked:                       models.NewOptional(models.ToPointer(float64(41.16))),
            McapToTvlRatio:                         models.NewOptional(models.ToPointer(float64(245.44))),
            FdvToTvlRatio:                          models.NewOptional(models.ToPointer(float64(212.54))),
            Roi:                                    models.NewOptional(models.ToPointer(models.Roi{
                Times:                models.ToPointer(float64(28.88)),
                Currency:             models.ToPointer("currency0"),
                Percentage:           models.ToPointer(float64(145.98)),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            })),
            AdditionalProperties:                   map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        CommunityData:                   models.ToPointer(models.CommunityData1{
            FacebookLikes:            models.NewOptional(models.ToPointer(float64(230.38))),
            RedditAveragePosts48H:    models.ToPointer(float64(178.44)),
            RedditAverageComments48H: models.ToPointer(float64(47.96)),
            RedditSubscribers:        models.ToPointer(float64(50.74)),
            RedditAccountsActive48H:  models.ToPointer(float64(153.56)),
            AdditionalProperties:     map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        StatusUpdates:                   []models.StatusUpdate{
            models.StatusUpdate{
                Description:          models.ToPointer("description4"),
                Category:             models.ToPointer("category2"),
                CreatedAt:            models.ToPointer("created_at2"),
                User:                 models.ToPointer("user4"),
                UserTitle:            models.ToPointer("user_title8"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        LastUpdated:                     "last_updated2",
        AdditionalProperties:            map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

