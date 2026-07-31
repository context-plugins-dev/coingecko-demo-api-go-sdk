
# Coins Contract Address

*This model accepts additional fields of type interface{}.*

## Structure

`CoinsContractAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Coin ID |
| `Symbol` | `string` | Required | Coin symbol |
| `Name` | `string` | Required | Coin name |
| `WebSlug` | `string` | Required | Coin web slug |
| `AssetPlatformId` | `*string` | Required | Coin asset platform ID |
| `Platforms` | `map[string]string` | Required | Coin asset platform and contract address |
| `DetailPlatforms` | [`map[string]models.DetailPlatforms`](../../doc/models/detail-platforms.md) | Required | Detailed coin asset platform and contract address |
| `BlockTimeInMinutes` | [`float64`](../../doc/models/precision.md) | Required | Blockchain block time in minutes |
| `HashingAlgorithm` | `*string` | Required | Blockchain hashing algorithm |
| `Categories` | `[]string` | Required | Coin categories |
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
| `ContractAddress` | `string` | Required | Coin contract address |
| `SentimentVotesUpPercentage` | [`*float64`](../../doc/models/precision.md) | Required | Sentiment votes up percentage |
| `SentimentVotesDownPercentage` | [`*float64`](../../doc/models/precision.md) | Required | Sentiment votes down percentage |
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
    coinsContractAddress := models.CoinsContractAddress{
        Id:                              "id6",
        Symbol:                          "symbol2",
        Name:                            "name6",
        WebSlug:                         "web_slug6",
        AssetPlatformId:                 models.ToPointer("asset_platform_id8"),
        Platforms:                       map[string]string{
            "key0": "platforms1",
        },
        DetailPlatforms:                 map[string]models.DetailPlatforms{
            "key0": models.DetailPlatforms{
                DecimalPlace:         models.NewOptional(models.ToPointer(250)),
                ContractAddress:      models.ToPointer("contract_address4"),
                GeckoterminalUrl:     models.ToPointer("geckoterminal_url0"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            "key1": models.DetailPlatforms{
                DecimalPlace:         models.NewOptional(models.ToPointer(250)),
                ContractAddress:      models.ToPointer("contract_address4"),
                GeckoterminalUrl:     models.ToPointer("geckoterminal_url0"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        BlockTimeInMinutes:              float64(93.18),
        HashingAlgorithm:                models.ToPointer("hashing_algorithm4"),
        Categories:                      []string{
            "categories2",
            "categories1",
            "categories0",
        },
        PreviewListing:                  false,
        PublicNotice:                    models.ToPointer("public_notice4"),
        AdditionalNotices:               []string{
            "additional_notices1",
            "additional_notices0",
        },
        HasSupplyBreakdown:              false,
        Localization:                    map[string]string{
            "key0": "localization8",
            "key1": "localization9",
        },
        Description:                     map[string]string{
            "key0": "description1",
            "key1": "description2",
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
        CountryOrigin:                   "country_origin6",
        GenesisDate:                     models.ToPointer("genesis_date0"),
        ContractAddress:                 "contract_address0",
        SentimentVotesUpPercentage:      models.ToPointer(float64(36.82)),
        SentimentVotesDownPercentage:    models.ToPointer(float64(37.6)),
        WatchlistPortfolioUsers:         float64(195.84),
        MarketCapRank:                   models.ToPointer(16),
        MarketCapRankWithRehypothecated: models.ToPointer(252),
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
        DeveloperData:                   models.ToPointer(models.DeveloperData1{
            Forks:                          models.ToPointer(float64(63.8)),
            Stars:                          models.ToPointer(float64(132.7)),
            Subscribers:                    models.ToPointer(float64(173.76)),
            TotalIssues:                    models.ToPointer(float64(68.92)),
            ClosedIssues:                   models.ToPointer(float64(119.96)),
            AdditionalProperties:           map[string]interface{}{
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
        LastUpdated:                     "last_updated8",
        Tickers:                         []models.Ticker1{
            models.Ticker1{
                Base:                   models.ToPointer("base6"),
                Target:                 models.ToPointer("target2"),
                Market:                 models.ToPointer(models.Market1{
                    Name:                 models.ToPointer("name0"),
                    Identifier:           models.ToPointer("identifier2"),
                    HasTradingIncentive:  models.ToPointer(false),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                Last:                   models.ToPointer(float64(99.8)),
                Volume:                 models.ToPointer(float64(36.06)),
                AdditionalProperties:   map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            models.Ticker1{
                Base:                   models.ToPointer("base6"),
                Target:                 models.ToPointer("target2"),
                Market:                 models.ToPointer(models.Market1{
                    Name:                 models.ToPointer("name0"),
                    Identifier:           models.ToPointer("identifier2"),
                    HasTradingIncentive:  models.ToPointer(false),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                Last:                   models.ToPointer(float64(99.8)),
                Volume:                 models.ToPointer(float64(36.06)),
                AdditionalProperties:   map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        AdditionalProperties:            map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

