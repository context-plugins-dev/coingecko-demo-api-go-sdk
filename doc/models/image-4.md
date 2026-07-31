
# Image 4

Project image URLs

*This model accepts additional fields of type interface{}.*

## Structure

`Image4`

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
    image4 := models.Image4{
        Thumb:                models.ToPointer("thumb2"),
        Small:                models.ToPointer("small8"),
        Large:                models.ToPointer("large4"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

