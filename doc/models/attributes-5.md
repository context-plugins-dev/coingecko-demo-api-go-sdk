
# Attributes 5

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `string` | Required | Token contract address |
| `Name` | `string` | Required | Token name |
| `Symbol` | `string` | Required | Token symbol |
| `Decimals` | `int` | Required | Token decimals |
| `ImageUrl` | `*string` | Required | Token image URL |
| `CoingeckoCoinId` | `*string` | Required | CoinGecko coin ID |
| `Websites` | `[]string` | Required | Token websites |
| `DiscordUrl` | `*string` | Required | Discord URL |
| `FarcasterUrl` | `*string` | Required | Farcaster URL |
| `ZoraUrl` | `*string` | Required | Zora URL |
| `TelegramHandle` | `*string` | Required | Telegram handle |
| `TwitterHandle` | `*string` | Required | Twitter handle |
| `Description` | `*string` | Required | Token description |
| `GtScore` | [`*float64`](../../doc/models/precision.md) | Required | GeckoTerminal trust score |
| `MetadataUpdatedAt` | `string` | Required | Metadata last updated timestamp |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes5 := models.Attributes5{
        Address:              "address6",
        Name:                 "name0",
        Symbol:               "symbol8",
        Decimals:             248,
        ImageUrl:             models.ToPointer("image_url6"),
        CoingeckoCoinId:      models.ToPointer("coingecko_coin_id8"),
        Websites:             []string{
            "websites9",
        },
        DiscordUrl:           models.ToPointer("discord_url4"),
        FarcasterUrl:         models.ToPointer("farcaster_url2"),
        ZoraUrl:              models.ToPointer("zora_url0"),
        TelegramHandle:       models.ToPointer("telegram_handle2"),
        TwitterHandle:        models.ToPointer("twitter_handle4"),
        Description:          models.ToPointer("description0"),
        GtScore:              models.ToPointer(float64(117.06)),
        MetadataUpdatedAt:    "metadata_updated_at4",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

