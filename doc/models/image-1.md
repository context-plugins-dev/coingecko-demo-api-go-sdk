
# Image 1

Coin image URL

*This model accepts additional fields of type interface{}.*

## Structure

`Image1`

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
    image1 := models.Image1{
        Thumb:                models.ToPointer("thumb6"),
        Small:                models.ToPointer("small2"),
        Large:                models.ToPointer("large0"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

