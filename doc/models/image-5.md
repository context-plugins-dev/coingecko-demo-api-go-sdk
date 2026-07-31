
# Image 5

NFT collection image URLs

*This model accepts additional fields of type interface{}.*

## Structure

`Image5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Small` | `*string` | Optional | - |
| `Small2X` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    image5 := models.Image5{
        Small:                models.ToPointer("small6"),
        Small2X:              models.ToPointer("small_2x6"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

