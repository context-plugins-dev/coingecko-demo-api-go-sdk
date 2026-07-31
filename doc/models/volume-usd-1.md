
# Volume Usd 1

Volume in USD

*This model accepts additional fields of type interface{}.*

## Structure

`VolumeUsd1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `H24` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    volumeUsd1 := models.VolumeUsd1{
        H24:                  models.ToPointer("h248"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

