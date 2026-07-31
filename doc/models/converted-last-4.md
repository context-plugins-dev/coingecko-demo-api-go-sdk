
# Converted Last 4

Derivative converted last price

*This model accepts additional fields of type interface{}.*

## Structure

`ConvertedLast4`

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
    convertedLast4 := models.ConvertedLast4{
        Btc:                  models.ToPointer("btc2"),
        Eth:                  models.ToPointer("eth0"),
        Usd:                  models.ToPointer("usd0"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

