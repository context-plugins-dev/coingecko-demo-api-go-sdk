
# Data 10

*This model accepts additional fields of type interface{}.*

## Structure

`Data10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Token identifier |
| `Type` | `string` | Required | Resource type |
| `Attributes` | [`models.Attributes5`](../../doc/models/attributes-5.md) | Required | - |
| `Relationships` | [`models.Relationships1`](../../doc/models/relationships-1.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data10 := models.Data10{
        Id:                   "id6",
        Type:                 "type6",
        Attributes:           models.Attributes5{
            Address:              "address0",
            Name:                 "name4",
            Symbol:               "symbol6",
            Decimals:             220,
            ImageUrl:             models.ToPointer("image_url0"),
            CoingeckoCoinId:      models.ToPointer("coingecko_coin_id4"),
            Websites:             []string{
                "websites5",
                "websites6",
            },
            DiscordUrl:           models.ToPointer("discord_url8"),
            FarcasterUrl:         models.ToPointer("farcaster_url6"),
            ZoraUrl:              models.ToPointer("zora_url4"),
            TelegramHandle:       models.ToPointer("telegram_handle2"),
            TwitterHandle:        models.ToPointer("twitter_handle8"),
            Description:          models.ToPointer("description4"),
            GtScore:              models.ToPointer(float64(173.1)),
            MetadataUpdatedAt:    "metadata_updated_at8",
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Relationships:        models.Relationships1{
            Network:              models.ToPointer(models.Network{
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

