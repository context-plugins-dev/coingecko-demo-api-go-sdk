
# Data

*This model accepts additional fields of type interface{}.*

## Structure

`Data`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActiveCryptocurrencies` | `int` | Required | Number of active cryptocurrencies |
| `UpcomingIcos` | `int` | Required | Number of upcoming ICOs |
| `OngoingIcos` | `int` | Required | Number of ongoing ICOs |
| `EndedIcos` | `int` | Required | Number of ended ICOs |
| `Markets` | `int` | Required | Number of exchanges |
| `TotalMarketCap` | [`map[string]float64`](../../doc/models/precision.md) | Required | Total cryptocurrency market cap by currency |
| `TotalVolume` | [`map[string]float64`](../../doc/models/precision.md) | Required | Total cryptocurrency volume by currency |
| `MarketCapPercentage` | [`map[string]float64`](../../doc/models/precision.md) | Required | Market cap percentage by coin |
| `MarketCapChangePercentage24HUsd` | [`float64`](../../doc/models/precision.md) | Required | Market cap change percentage in 24 hours in USD |
| `VolumeChangePercentage24HUsd` | [`float64`](../../doc/models/precision.md) | Required | Volume change percentage in 24 hours in USD |
| `UpdatedAt` | `int` | Required | Last updated time in UNIX timestamp |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data := models.Data{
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
    }

}
```

