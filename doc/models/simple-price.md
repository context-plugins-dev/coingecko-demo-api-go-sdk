
# Simple Price

*This model accepts additional fields of type interface{}.*

## Structure

`SimplePrice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Usd` | [`*float64`](../../doc/models/precision.md) | Optional | Price in the target currency |
| `UsdMarketCap` | [`*float64`](../../doc/models/precision.md) | Optional | Market capitalization in the target currency |
| `Usd24HVol` | [`*float64`](../../doc/models/precision.md) | Optional | 24-hour trading volume in the target currency |
| `Usd24HChange` | [`*float64`](../../doc/models/precision.md) | Optional | 24-hour price change percentage in the target currency |
| `LastUpdatedAt` | [`*float64`](../../doc/models/precision.md) | Optional | Last updated timestamp in UNIX seconds |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    simplePrice := models.SimplePrice{
        Usd:                  models.ToPointer(float64(64.78)),
        UsdMarketCap:         models.ToPointer(float64(103.96)),
        Usd24HVol:            models.ToPointer(float64(36.12)),
        Usd24HChange:         models.ToPointer(float64(234.52)),
        LastUpdatedAt:        models.ToPointer(float64(14.9)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

