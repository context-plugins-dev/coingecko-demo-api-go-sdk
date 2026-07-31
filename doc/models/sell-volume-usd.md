
# Sell Volume Usd

Sell volume in USD over various timeframes

*This model accepts additional fields of type interface{}.*

## Structure

`SellVolumeUsd`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `M5` | `*string` | Optional | - |
| `M15` | `*string` | Optional | - |
| `M30` | `*string` | Optional | - |
| `H1` | `*string` | Optional | - |
| `H6` | `*string` | Optional | - |
| `H24` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    sellVolumeUsd := models.SellVolumeUsd{
        M5:                   models.ToPointer("m54"),
        M15:                  models.ToPointer("m152"),
        M30:                  models.ToPointer("m300"),
        H1:                   models.ToPointer("h14"),
        H6:                   models.ToPointer("h66"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

