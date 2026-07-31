
# Project

Project information

*This model accepts additional fields of type interface{}.*

## Structure

`Project`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `*string` | Optional | Project type |
| `Id` | `*string` | Optional | Project ID |
| `Name` | `*string` | Optional | Project name |
| `Image` | [`*models.Image4`](../../doc/models/image-4.md) | Optional | Project image URLs |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    project := models.Project{
        Type:                 models.ToPointer("type4"),
        Id:                   models.ToPointer("id6"),
        Name:                 models.ToPointer("name6"),
        Image:                models.ToPointer(models.Image4{
            Thumb:                models.ToPointer("thumb4"),
            Small:                models.ToPointer("small0"),
            Large:                models.ToPointer("large8"),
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

