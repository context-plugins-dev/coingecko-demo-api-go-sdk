
# Volume Usd 2

*This model accepts additional fields of type interface{}.*

## Structure

`VolumeUsd2`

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
    volumeUsd2 := models.VolumeUsd2{
        M5:                   models.ToPointer("m52"),
        M15:                  models.ToPointer("m154"),
        M30:                  models.ToPointer("m308"),
        H1:                   models.ToPointer("h12"),
        H6:                   models.ToPointer("h64"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

