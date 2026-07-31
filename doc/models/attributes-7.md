
# Attributes 7

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `string` | Required | Token contract address |
| `Name` | `string` | Required | Token name |
| `Symbol` | `string` | Required | Token symbol |
| `Decimals` | `int` | Required | Token decimals |
| `ImageUrl` | `*string` | Required | Token image URL |
| `Image` | [`models.Image6`](../../doc/models/image-6.md) | Required | Token image URLs in different sizes |
| `BannerImageUrl` | `*string` | Required | Token banner image URL |
| `CoingeckoCoinId` | `*string` | Required | CoinGecko coin ID |
| `Websites` | `[]string` | Required | Token websites |
| `DiscordUrl` | `*string` | Required | Discord URL |
| `FarcasterUrl` | `*string` | Required | Farcaster URL |
| `ZoraUrl` | `*string` | Required | Zora URL |
| `TelegramHandle` | `*string` | Required | Telegram handle |
| `TwitterHandle` | `*string` | Required | Twitter handle |
| `Description` | `*string` | Required | Token description |
| `GtScore` | [`float64`](../../doc/models/precision.md) | Required | GeckoTerminal trust score |
| `GtScoreDetails` | [`models.GtScoreDetails`](../../doc/models/gt-score-details.md) | Required | GeckoTerminal trust score breakdown |
| `GtVerified` | `bool` | Required | Whether the token is verified on GeckoTerminal |
| `Categories` | `[]string` | Required | Token categories |
| `GtCategoryIds` | `[]string` | Required | GeckoTerminal category IDs |
| `Holders` | [`models.Holders`](../../doc/models/holders.md) | Required | Token holder information |
| `MintAuthority` | `*string` | Required | Mint authority status |
| `FreezeAuthority` | `*string` | Required | Freeze authority status |
| `IsHoneypot` | [`models.Attributes7IsHoneypot`](../../doc/models/containers/attributes-7-is-honeypot.md) | Required | This is a container for one-of cases. |
| `DeveloperAddress` | `*string` | Required | Developer wallet address |
| `DeveloperHoldingPercentage` | `*string` | Required | Developer holding as a percentage of total supply |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes7 := models.Attributes7{
        Address:                    "address6",
        Name:                       "name0",
        Symbol:                     "symbol8",
        Decimals:                   50,
        ImageUrl:                   models.ToPointer("image_url6"),
        Image:                      models.Image6{
            Thumb:                models.ToPointer("thumb4"),
            Small:                models.ToPointer("small0"),
            Large:                models.ToPointer("large8"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        BannerImageUrl:             models.ToPointer("banner_image_url8"),
        CoingeckoCoinId:            models.ToPointer("coingecko_coin_id8"),
        Websites:                   []string{
            "websites7",
            "websites6",
        },
        DiscordUrl:                 models.ToPointer("discord_url4"),
        FarcasterUrl:               models.ToPointer("farcaster_url2"),
        ZoraUrl:                    models.ToPointer("zora_url0"),
        TelegramHandle:             models.ToPointer("telegram_handle2"),
        TwitterHandle:              models.ToPointer("twitter_handle6"),
        Description:                models.ToPointer("description0"),
        GtScore:                    float64(58.76),
        GtScoreDetails:             models.GtScoreDetails{
            Pool:                 models.ToPointer(float64(155.82)),
            Transaction:          models.ToPointer(float64(141.8)),
            Creation:             models.ToPointer(float64(88.54)),
            Info:                 models.ToPointer(float64(69.28)),
            Holders:              models.ToPointer(float64(31.82)),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        GtVerified:                 false,
        Categories:                 []string{
            "categories4",
            "categories5",
        },
        GtCategoryIds:              []string{
            "gt_category_ids8",
            "gt_category_ids7",
            "gt_category_ids6",
        },
        Holders:                    models.Holders{
            Count:                  models.ToPointer(46),
            DistributionPercentage: map[string]string{
                "key0": "distribution_percentage0",
                "key1": "distribution_percentage1",
            },
            LastUpdated:            models.ToPointer("last_updated8"),
            AdditionalProperties:   map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        MintAuthority:              models.ToPointer("mint_authority2"),
        FreezeAuthority:            models.ToPointer("freeze_authority8"),
        IsHoneypot:                 models.Attributes7IsHoneypotContainer.FromBoolean(true),
        DeveloperAddress:           models.ToPointer("developer_address4"),
        DeveloperHoldingPercentage: models.ToPointer("developer_holding_percentage8"),
        AdditionalProperties:       map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

