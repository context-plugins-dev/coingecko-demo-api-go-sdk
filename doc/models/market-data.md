
# Market Data

Market data at the given date

*This model accepts additional fields of type interface{}.*

## Structure

`MarketData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CurrentPrice` | [`map[string]float64`](../../doc/models/precision.md) | Optional | Current price keyed by currency |
| `MarketCap` | [`map[string]float64`](../../doc/models/precision.md) | Optional | Market capitalization keyed by currency |
| `TotalVolume` | [`map[string]float64`](../../doc/models/precision.md) | Optional | Total trading volume keyed by currency |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    marketData := models.MarketData{
        CurrentPrice:         map[string]float64{
            "key0": float64(155.85),
            "key1": float64(155.86),
        },
        MarketCap:            map[string]float64{
            "key0": float64(57.59),
            "key1": float64(57.6),
        },
        TotalVolume:          map[string]float64{
            "key0": float64(155.84),
            "key1": float64(155.85),
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

