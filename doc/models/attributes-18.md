
# Attributes 18

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Network name |
| `CoingeckoAssetPlatformId` | `string` | Required | Corresponding CoinGecko asset platform ID |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes18 := models.Attributes18{
        Name:                     "name2",
        CoingeckoAssetPlatformId: "coingecko_asset_platform_id0",
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

