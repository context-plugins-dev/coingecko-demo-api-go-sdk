
# Exchanges Id

*This model accepts additional fields of type interface{}.*

## Structure

`ExchangesId`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Exchange name |
| `YearEstablished` | [`*float64`](../../doc/models/precision.md) | Required | Year the exchange was established |
| `Country` | `*string` | Required | Country where the exchange is based |
| `Description` | `string` | Required | Exchange description |
| `Url` | `string` | Required | Exchange website URL |
| `Image` | `string` | Required | Exchange logo URL |
| `FacebookUrl` | `string` | Required | Facebook URL |
| `RedditUrl` | `string` | Required | Reddit URL |
| `TelegramUrl` | `string` | Required | Telegram URL |
| `SlackUrl` | `string` | Required | Slack URL |
| `OtherUrl1` | `string` | Required | Other URL 1 |
| `OtherUrl2` | `string` | Required | Other URL 2 |
| `TwitterHandle` | `string` | Required | Twitter handle |
| `HasTradingIncentive` | `bool` | Required | Whether the exchange has trading incentive |
| `Centralized` | `bool` | Required | Whether the exchange is centralized |
| `PublicNotice` | `string` | Required | Public notice |
| `AlertNotice` | `string` | Required | Alert notice |
| `TrustScore` | [`*float64`](../../doc/models/precision.md) | Required | Exchange trust score |
| `TrustScoreRank` | [`*float64`](../../doc/models/precision.md) | Required | Exchange trust score rank |
| `Coins` | [`float64`](../../doc/models/precision.md) | Required | Number of coins listed |
| `Pairs` | [`float64`](../../doc/models/precision.md) | Required | Number of trading pairs |
| `TradeVolume24HBtc` | [`float64`](../../doc/models/precision.md) | Required | Exchange 24h trading volume in BTC |
| `Tickers` | [`[]models.Ticker3`](../../doc/models/ticker-3.md) | Required | Exchange tickers |
| `StatusUpdates` | [`[]models.StatusUpdate2`](../../doc/models/status-update-2.md) | Required | Status updates |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    exchangesId := models.ExchangesId{
        Name:                 "name8",
        YearEstablished:      models.ToPointer(float64(3.64)),
        Country:              models.ToPointer("country2"),
        Description:          "description8",
        Url:                  "url2",
        Image:                "image8",
        FacebookUrl:          "facebook_url0",
        RedditUrl:            "reddit_url6",
        TelegramUrl:          "telegram_url8",
        SlackUrl:             "slack_url4",
        OtherUrl1:            "other_url_10",
        OtherUrl2:            "other_url_24",
        TwitterHandle:        "twitter_handle2",
        HasTradingIncentive:  false,
        Centralized:          false,
        PublicNotice:         "public_notice2",
        AlertNotice:          "alert_notice6",
        TrustScore:           models.ToPointer(float64(30.78)),
        TrustScoreRank:       models.ToPointer(float64(127.6)),
        Coins:                float64(44.82),
        Pairs:                float64(39.5),
        TradeVolume24HBtc:    float64(120.72),
        Tickers:              []models.Ticker3{
            models.Ticker3{
                Base:                   models.ToPointer("base6"),
                Target:                 models.ToPointer("target2"),
                Market:                 models.ToPointer(models.Market3{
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
        StatusUpdates:        []models.StatusUpdate2{
            models.StatusUpdate2{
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
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

