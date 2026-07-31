
# Coin

*This model accepts additional fields of type interface{}.*

## Structure

`Coin`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Coin ID |
| `Name` | `string` | Required | Coin name |
| `ApiSymbol` | `string` | Required | Coin API symbol |
| `Symbol` | `string` | Required | Coin symbol |
| `MarketCapRank` | `*int` | Required | Coin market cap rank |
| `Thumb` | `string` | Required | Coin thumb image URL |
| `Large` | `string` | Required | Coin large image URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    coin := models.Coin{
        Id:                   "id4",
        Name:                 "name4",
        ApiSymbol:            "api_symbol2",
        Symbol:               "symbol6",
        MarketCapRank:        models.ToPointer(238),
        Thumb:                "thumb2",
        Large:                "large6",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

