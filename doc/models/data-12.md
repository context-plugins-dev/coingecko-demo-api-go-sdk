
# Data 12

*This model accepts additional fields of type interface{}.*

## Structure

`Data12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Token identifier |
| `Type` | `string` | Required | Resource type |
| `Attributes` | [`models.Attributes7`](../../doc/models/attributes-7.md) | Required | - |
| `Relationships` | [`models.Relationships2`](../../doc/models/relationships-2.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data12 := models.Data12{
        Id:                   "id6",
        Type:                 "type4",
        Attributes:           models.Attributes7{
            Address:                    "address0",
            Name:                       "name4",
            Symbol:                     "symbol6",
            Decimals:                   220,
            ImageUrl:                   models.ToPointer("image_url0"),
            Image:                      models.Image6{
                Thumb:                models.ToPointer("thumb4"),
                Small:                models.ToPointer("small0"),
                Large:                models.ToPointer("large8"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            BannerImageUrl:             models.ToPointer("banner_image_url6"),
            CoingeckoCoinId:            models.ToPointer("coingecko_coin_id4"),
            Websites:                   []string{
                "websites5",
                "websites6",
            },
            DiscordUrl:                 models.ToPointer("discord_url8"),
            FarcasterUrl:               models.ToPointer("farcaster_url6"),
            ZoraUrl:                    models.ToPointer("zora_url4"),
            TelegramHandle:             models.ToPointer("telegram_handle2"),
            TwitterHandle:              models.ToPointer("twitter_handle8"),
            Description:                models.ToPointer("description4"),
            GtScore:                    float64(173.1),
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
                "categories8",
                "categories7",
            },
            GtCategoryIds:              []string{
                "gt_category_ids6",
                "gt_category_ids7",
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
            MintAuthority:              models.ToPointer("mint_authority6"),
            FreezeAuthority:            models.ToPointer("freeze_authority2"),
            IsHoneypot:                 models.Attributes7IsHoneypotContainer.FromBoolean(true),
            DeveloperAddress:           models.ToPointer("developer_address0"),
            DeveloperHoldingPercentage: models.ToPointer("developer_holding_percentage2"),
            AdditionalProperties:       map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Relationships:        models.Relationships2{
            Pool:                 models.ToPointer(models.Pool2{
                Data:                 models.ToPointer(models.Data5{
                    Id:                   models.ToPointer("id0"),
                    Type:                 models.ToPointer("type0"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            }),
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

