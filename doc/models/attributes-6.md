
# Attributes 6

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `*string` | Optional | - |
| `CoingeckoAssetPlatformId` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes6 := models.Attributes6{
        Name:                     models.ToPointer("name2"),
        CoingeckoAssetPlatformId: models.ToPointer("coingecko_asset_platform_id0"),
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

