
# Attributes 13

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `*string` | Optional | - |
| `Name` | `*string` | Optional | - |
| `Symbol` | `*string` | Optional | - |
| `Decimals` | `*int` | Optional | - |
| `ImageUrl` | `models.Optional[string]` | Optional | - |
| `CoingeckoCoinId` | `models.Optional[string]` | Optional | - |
| `CoingeckoAssetPlatformId` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes13 := models.Attributes13{
        Address:                  models.ToPointer("address2"),
        Name:                     models.ToPointer("name6"),
        Symbol:                   models.ToPointer("symbol8"),
        Decimals:                 models.ToPointer(94),
        ImageUrl:                 models.NewOptional(models.ToPointer("image_url2")),
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

