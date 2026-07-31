
# Asset Platform

*This model accepts additional fields of type interface{}.*

## Structure

`AssetPlatform`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Asset platform ID |
| `ChainIdentifier` | [`*float64`](../../doc/models/precision.md) | Required | Chainlist's chain ID |
| `Name` | `string` | Required | Chain name |
| `Shortname` | `string` | Required | Chain shortname |
| `NativeCoinId` | `*string` | Required | Chain native coin ID |
| `Image` | [`models.Image3`](../../doc/models/image-3.md) | Required | Asset platform image URLs |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    assetPlatform := models.AssetPlatform{
        Id:                   "id8",
        ChainIdentifier:      models.ToPointer(float64(188)),
        Name:                 "name8",
        Shortname:            "shortname8",
        NativeCoinId:         models.ToPointer("native_coin_id6"),
        Image:                models.Image3{
            Thumb:                models.ToPointer("thumb4"),
            Small:                models.ToPointer("small0"),
            Large:                models.ToPointer("large8"),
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

