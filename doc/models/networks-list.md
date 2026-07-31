
# Networks List

*This model accepts additional fields of type interface{}.*

## Structure

`NetworksList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`[]models.Data33`](../../doc/models/data-33.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    networksList := models.NetworksList{
        Data:                 []models.Data33{
            models.Data33{
                Id:                   "id0",
                Type:                 "type0",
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
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

