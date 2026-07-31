
# Links 2

NFT collection links

*This model accepts additional fields of type interface{}.*

## Structure

`Links2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Homepage` | `*string` | Optional | - |
| `Twitter` | `*string` | Optional | - |
| `Discord` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    links2 := models.Links2{
        Homepage:             models.ToPointer("homepage0"),
        Twitter:              models.ToPointer("twitter0"),
        Discord:              models.ToPointer("discord4"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

