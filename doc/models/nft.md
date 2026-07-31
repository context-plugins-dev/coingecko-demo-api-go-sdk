
# Nft

*This model accepts additional fields of type interface{}.*

## Structure

`Nft`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | NFT collection ID |
| `Name` | `string` | Required | NFT collection name |
| `Symbol` | `string` | Required | NFT collection symbol |
| `Thumb` | `string` | Required | NFT collection thumb image URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    nft := models.Nft{
        Id:                   "id4",
        Name:                 "name4",
        Symbol:               "symbol4",
        Thumb:                "thumb2",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

