
# Image 3

Asset platform image URLs

*This model accepts additional fields of type interface{}.*

## Structure

`Image3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Thumb` | `*string` | Optional | Thumbnail image URL |
| `Small` | `*string` | Optional | Small image URL |
| `Large` | `*string` | Optional | Large image URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    image3 := models.Image3{
        Thumb:                models.ToPointer("thumb4"),
        Small:                models.ToPointer("small0"),
        Large:                models.ToPointer("large2"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

