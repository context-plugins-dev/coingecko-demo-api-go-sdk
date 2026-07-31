
# Public Treasury Entity

*This model accepts additional fields of type interface{}.*

## Structure

`PublicTreasuryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Entity name |
| `Id` | `string` | Required | Entity ID |
| `Type` | `string` | Required | Entity type: company or government |
| `Symbol` | `*string` | Required | Stock market ticker symbol |
| `Country` | `string` | Required | Country code |
| `WebsiteUrl` | `string` | Required | Official website URL |
| `TwitterScreenName` | `string` | Required | Official Twitter handle |
| `TotalTreasuryValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Total current value of all holdings in USD |
| `UnrealizedPnl` | [`float64`](../../doc/models/precision.md) | Required | Unrealized profit and loss (current value minus total entry value) |
| `MNav` | [`float64`](../../doc/models/precision.md) | Required | Market to net asset value ratio |
| `TotalAssetValuePerShareUsd` | [`float64`](../../doc/models/precision.md) | Required | Total asset value per share in USD |
| `Holdings` | [`[]models.Holding`](../../doc/models/holding.md) | Required | List of cryptocurrency assets held by the entity |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    publicTreasuryEntity := models.PublicTreasuryEntity{
        Name:                       "name6",
        Id:                         "id6",
        Type:                       "type4",
        Symbol:                     models.ToPointer("symbol8"),
        Country:                    "country0",
        WebsiteUrl:                 "website_url4",
        TwitterScreenName:          "twitter_screen_name8",
        TotalTreasuryValueUsd:      float64(241.94),
        UnrealizedPnl:              float64(72.54),
        MNav:                       float64(126.4),
        TotalAssetValuePerShareUsd: float64(252.54),
        Holdings:                   []models.Holding{
            models.Holding{
                CoinId:                   "coin_id2",
                Amount:                   float64(230.38),
                PercentageOfTotalSupply:  float64(49.56),
                AmountPerShare:           float64(160.34),
                EntityValueUsdPercentage: float64(124.18),
                CurrentValueUsd:          float64(52.74),
                TotalEntryValueUsd:       float64(157.82),
                AverageEntryValueUsd:     float64(242.84),
                UnrealizedPnl:            float64(192.34),
                HoldingAmountChange:      models.ToPointer(models.HoldingAmountChange{
                    M7D:                  models.ToPointer(float64(136.38)),
                    M14D:                 models.ToPointer(float64(197.9)),
                    M30D:                 models.ToPointer(float64(160.12)),
                    M90D:                 models.ToPointer(float64(188.62)),
                    M1Y:                  models.ToPointer(float64(142.24)),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                HoldingChangePercentage:  models.ToPointer(models.HoldingChangePercentage{
                    M7D:                  models.ToPointer(float64(88.66)),
                    M14D:                 models.ToPointer(float64(150.18)),
                    M30D:                 models.ToPointer(float64(112.4)),
                    M90D:                 models.ToPointer(float64(19.66)),
                    M1Y:                  models.ToPointer(float64(94.52)),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                }),
                AdditionalProperties:     map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        AdditionalProperties:       map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

