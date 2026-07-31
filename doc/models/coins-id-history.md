
# Coins Id History

*This model accepts additional fields of type interface{}.*

## Structure

`CoinsIdHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Coin ID |
| `Symbol` | `string` | Required | Coin symbol |
| `Name` | `string` | Required | Coin name |
| `Localization` | `map[string]string` | Optional | Localized coin names keyed by locale code |
| `Image` | [`models.Image`](../../doc/models/image.md) | Required | Coin image URLs |
| `MarketData` | [`models.MarketData`](../../doc/models/market-data.md) | Required | Market data at the given date |
| `CommunityData` | [`models.CommunityData`](../../doc/models/community-data.md) | Required | Community engagement data |
| `DeveloperData` | [`models.DeveloperData`](../../doc/models/developer-data.md) | Required | Developer activity data |
| `PublicInterestStats` | [`models.PublicInterestStats`](../../doc/models/public-interest-stats.md) | Required | Public interest statistics |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    coinsIdHistory := models.CoinsIdHistory{
        Id:                   "id6",
        Symbol:               "symbol2",
        Name:                 "name6",
        Localization:         map[string]string{
            "key0": "localization8",
        },
        Image:                models.Image{
            Thumb:                models.ToPointer("thumb4"),
            Small:                models.ToPointer("small0"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        MarketData:           models.MarketData{
            CurrentPrice:         map[string]float64{
                "key0": float64(235.13),
                "key1": float64(235.14),
            },
            MarketCap:            map[string]float64{
                "key0": float64(150.21),
                "key1": float64(150.2),
                "key2": float64(150.19),
            },
            TotalVolume:          map[string]float64{
                "key0": float64(235.12),
                "key1": float64(235.13),
            },
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        CommunityData:        models.CommunityData{
            FacebookLikes:            models.NewOptional(models.ToPointer(float64(230.38))),
            RedditAveragePosts48H:    models.ToPointer(float64(178.44)),
            RedditAverageComments48H: models.ToPointer(float64(47.96)),
            RedditSubscribers:        models.NewOptional(models.ToPointer(float64(50.74))),
            RedditAccountsActive48H:  models.ToPointer(float64(153.56)),
            AdditionalProperties:     map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        DeveloperData:        models.DeveloperData{
            Forks:                        models.NewOptional(models.ToPointer(float64(63.8))),
            Stars:                        models.NewOptional(models.ToPointer(float64(132.7))),
            Subscribers:                  models.NewOptional(models.ToPointer(float64(173.76))),
            TotalIssues:                  models.NewOptional(models.ToPointer(float64(68.92))),
            ClosedIssues:                 models.NewOptional(models.ToPointer(float64(119.96))),
            AdditionalProperties:         map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        PublicInterestStats:  models.PublicInterestStats{
            AlexaRank:            models.NewOptional(models.ToPointer(float64(73.98))),
            BingMatches:          models.NewOptional(models.ToPointer(float64(52.2))),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

