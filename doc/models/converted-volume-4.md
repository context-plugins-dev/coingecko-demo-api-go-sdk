
# Converted Volume 4

Derivative converted volume

*This model accepts additional fields of type interface{}.*

## Structure

`ConvertedVolume4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Btc` | `*string` | Optional | - |
| `Eth` | `*string` | Optional | - |
| `Usd` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    convertedVolume4 := models.ConvertedVolume4{
        Btc:                  models.ToPointer("btc0"),
        Eth:                  models.ToPointer("eth8"),
        Usd:                  models.ToPointer("usd8"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

