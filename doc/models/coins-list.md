
# Coins List

*This model accepts additional fields of type interface{}.*

## Structure

`CoinsList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Coin ID |
| `Symbol` | `string` | Required | Coin symbol |
| `Name` | `string` | Required | Coin name |
| `Platforms` | `map[string]string` | Optional | Asset platform and contract address |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    coinsList := models.CoinsList{
        Id:                   "id4",
        Symbol:               "symbol4",
        Name:                 "name4",
        Platforms:            map[string]string{
            "key0": "platforms9",
            "key1": "platforms8",
            "key2": "platforms7",
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

