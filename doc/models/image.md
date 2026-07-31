
# Image

Coin image URLs

*This model accepts additional fields of type interface{}.*

## Structure

`Image`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Thumb` | `*string` | Optional | Thumbnail image URL |
| `Small` | `*string` | Optional | Small image URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    image := models.Image{
        Thumb:                models.ToPointer("thumb4"),
        Small:                models.ToPointer("small0"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

