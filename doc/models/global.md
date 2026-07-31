
# Global

*This model accepts additional fields of type interface{}.*

## Structure

`Global`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`models.Data`](../../doc/models/data.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    global := models.Global{
        Data:                 models.Data{
            ActiveCryptocurrencies:          30,
            UpcomingIcos:                    240,
            OngoingIcos:                     82,
            EndedIcos:                       248,
            Markets:                         174,
            TotalMarketCap:                  map[string]float64{
                "key0": float64(247.83),
            },
            TotalVolume:                     map[string]float64{
                "key0": float64(99.58),
                "key1": float64(99.59),
                "key2": float64(99.6),
            },
            MarketCapPercentage:             map[string]float64{
                "key0": float64(221.81),
            },
            MarketCapChangePercentage24HUsd: float64(5.14),
            VolumeChangePercentage24HUsd:    float64(67.82),
            UpdatedAt:                       120,
            AdditionalProperties:            map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

