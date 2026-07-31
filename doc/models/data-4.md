
# Data 4

*This model accepts additional fields of type interface{}.*

## Structure

`Data4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MarketCap` | [`float64`](../../doc/models/precision.md) | Required | Category market cap |
| `MarketCapBtc` | [`float64`](../../doc/models/precision.md) | Required | Category market cap in BTC |
| `TotalVolume` | [`float64`](../../doc/models/precision.md) | Required | Category total volume |
| `TotalVolumeBtc` | [`float64`](../../doc/models/precision.md) | Required | Category total volume in BTC |
| `MarketCapChangePercentage24H` | [`map[string]float64`](../../doc/models/precision.md) | Required | Category market cap change percentage in 24 hours by currency |
| `Sparkline` | `string` | Required | Category sparkline image URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data4 := models.Data4{
        MarketCap:                    float64(0.64),
        MarketCapBtc:                 float64(93),
        TotalVolume:                  float64(85.58),
        TotalVolumeBtc:               float64(243.8),
        MarketCapChangePercentage24H: map[string]float64{
            "key0": float64(42.09),
        },
        Sparkline:                    "sparkline4",
        AdditionalProperties:         map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

