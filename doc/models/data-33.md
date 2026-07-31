
# Data 33

*This model accepts additional fields of type interface{}.*

## Structure

`Data33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Network identifier |
| `Type` | `string` | Required | Resource type |
| `Attributes` | [`models.Attributes18`](../../doc/models/attributes-18.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data33 := models.Data33{
        Id:                   "id2",
        Type:                 "type2",
        Attributes:           models.Attributes18{
            Name:                     "name4",
            CoingeckoAssetPlatformId: "coingecko_asset_platform_id2",
            AdditionalProperties:     map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

