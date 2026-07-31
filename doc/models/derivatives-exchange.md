
# Derivatives Exchange

*This model accepts additional fields of type interface{}.*

## Structure

`DerivativesExchange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Derivatives exchange name |
| `Id` | `string` | Required | Derivatives exchange ID |
| `OpenInterestBtc` | [`float64`](../../doc/models/precision.md) | Required | Derivatives exchange open interest in BTC |
| `TradeVolume24HBtc` | `string` | Required | Derivatives exchange trade volume in BTC in 24 hours |
| `NumberOfPerpetualPairs` | `int` | Required | Number of perpetual pairs in the derivatives exchange |
| `NumberOfFuturesPairs` | `int` | Required | Number of futures pairs in the derivatives exchange |
| `Image` | `string` | Required | Derivatives exchange image URL |
| `YearEstablished` | `*int` | Required | Derivatives exchange established year |
| `Country` | `*string` | Required | Derivatives exchange incorporated country |
| `Description` | `string` | Required | Derivatives exchange description |
| `Url` | `string` | Required | Derivatives exchange website URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    derivativesExchange := models.DerivativesExchange{
        Name:                   "name8",
        Id:                     "id8",
        OpenInterestBtc:        float64(68.38),
        TradeVolume24HBtc:      "trade_volume_24h_btc2",
        NumberOfPerpetualPairs: 148,
        NumberOfFuturesPairs:   128,
        Image:                  "image8",
        YearEstablished:        models.ToPointer(36),
        Country:                models.ToPointer("country2"),
        Description:            "description8",
        Url:                    "url2",
        AdditionalProperties:   map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

