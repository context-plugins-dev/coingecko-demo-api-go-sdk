
# Included 6

*This model accepts additional fields of type interface{}.*

## Structure

`Included6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `*string` | Optional | - |
| `Type` | `*string` | Optional | - |
| `Attributes` | [`*models.Attributes13`](../../doc/models/attributes-13.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    included6 := models.Included6{
        Id:                   models.ToPointer("id6"),
        Type:                 models.ToPointer("type4"),
        Attributes:           models.ToPointer(models.Attributes13{
            Address:                  models.ToPointer("address0"),
            Name:                     models.ToPointer("name4"),
            Symbol:                   models.ToPointer("symbol6"),
            Decimals:                 models.ToPointer(220),
            ImageUrl:                 models.NewOptional(models.ToPointer("image_url0")),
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

