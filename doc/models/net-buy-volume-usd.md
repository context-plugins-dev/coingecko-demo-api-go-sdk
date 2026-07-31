
# Net Buy Volume Usd

Net buy volume in USD over various timeframes

*This model accepts additional fields of type interface{}.*

## Structure

`NetBuyVolumeUsd`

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
    netBuyVolumeUsd := models.NetBuyVolumeUsd{
        M5:                   models.ToPointer("m58"),
        M15:                  models.ToPointer("m158"),
        M30:                  models.ToPointer("m304"),
        H1:                   models.ToPointer("h18"),
        H6:                   models.ToPointer("h60"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

