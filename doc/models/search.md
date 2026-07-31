
# Search

*This model accepts additional fields of type interface{}.*

## Structure

`Search`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Coins` | [`[]models.Coin`](../../doc/models/coin.md) | Required | - |
| `Exchanges` | [`[]models.Exchange`](../../doc/models/exchange.md) | Required | - |
| `Icos` | `[]interface{}` | Required | - |
| `Categories` | [`[]models.Category`](../../doc/models/category.md) | Required | - |
| `Nfts` | [`[]models.Nft`](../../doc/models/nft.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    search := models.Search{
        Coins:                []models.Coin{
            models.Coin{
                Id:                   "id0",
                Name:                 "name0",
                ApiSymbol:            "api_symbol8",
                Symbol:               "symbol2",
                MarketCapRank:        models.ToPointer(74),
                Thumb:                "thumb8",
                Large:                "large2",
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        Exchanges:            []models.Exchange{
            models.Exchange{
                Id:                   "id2",
                Name:                 "name2",
                MarketType:           "market_type8",
                Thumb:                "thumb0",
                Large:                "large4",
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        Icos:                 []interface{}{
            interface{}("[key1, val1][key2, val2]"),
            interface{}("[key1, val1][key2, val2]"),
        },
        Categories:           []models.Category{
            models.Category{
                Id:                   "id8",
                Name:                 "name8",
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        Nfts:                 []models.Nft{
            models.Nft{
                Id:                   "id2",
                Name:                 "name2",
                Symbol:               "symbol6",
                Thumb:                "thumb0",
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

