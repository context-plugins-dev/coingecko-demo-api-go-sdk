
# Image 6

Token image URLs in different sizes

*This model accepts additional fields of type interface{}.*

## Structure

`Image6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Thumb` | `*string` | Optional | - |
| `Small` | `*string` | Optional | - |
| `Large` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    image6 := models.Image6{
        Thumb:                models.ToPointer("thumb4"),
        Small:                models.ToPointer("small0"),
        Large:                models.ToPointer("large2"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

