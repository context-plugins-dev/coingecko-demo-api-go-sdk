
# Included 2

*This model accepts additional fields of type interface{}.*

## Structure

`Included2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `*string` | Optional | - |
| `Type` | `*string` | Optional | - |
| `Attributes` | [`*models.Attributes6`](../../doc/models/attributes-6.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    included2 := models.Included2{
        Id:                   models.ToPointer("id6"),
        Type:                 models.ToPointer("type6"),
        Attributes:           models.ToPointer(models.Attributes6{
            Name:                     models.ToPointer("name4"),
            CoingeckoAssetPlatformId: models.ToPointer("coingecko_asset_platform_id2"),
            AdditionalProperties:     map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

