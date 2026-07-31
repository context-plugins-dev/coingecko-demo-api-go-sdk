
# Included

*This model accepts additional fields of type interface{}.*

## Structure

`Included`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `*string` | Optional | - |
| `Type` | `*string` | Optional | - |
| `Attributes` | [`*models.Attributes1`](../../doc/models/attributes-1.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    included := models.Included{
        Id:                   models.ToPointer("id2"),
        Type:                 models.ToPointer("type8"),
        Attributes:           models.ToPointer(models.Attributes1{
            Address:              models.ToPointer("address0"),
            Name:                 models.ToPointer("name4"),
            Symbol:               models.ToPointer("symbol6"),
            Decimals:             models.ToPointer(220),
            ImageUrl:             models.ToPointer("image_url0"),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

