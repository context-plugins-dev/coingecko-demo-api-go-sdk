
# Exchange 1

*This model accepts additional fields of type interface{}.*

## Structure

`Exchange1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Exchange ID |
| `Name` | `string` | Required | Exchange name |
| `YearEstablished` | [`*float64`](../../doc/models/precision.md) | Required | Year the exchange was established |
| `Country` | `*string` | Required | Country where the exchange is based |
| `Description` | `string` | Required | Exchange description |
| `Url` | `string` | Required | Exchange website URL |
| `Image` | `string` | Required | Exchange logo URL |
| `HasTradingIncentive` | `bool` | Required | Whether the exchange has trading incentive |
| `TrustScore` | [`*float64`](../../doc/models/precision.md) | Required | Exchange trust score |
| `TrustScoreRank` | [`*float64`](../../doc/models/precision.md) | Required | Exchange trust score rank |
| `TradeVolume24HBtc` | [`float64`](../../doc/models/precision.md) | Required | Exchange 24h trading volume in BTC |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    exchange1 := models.Exchange1{
        Id:                   "id8",
        Name:                 "name8",
        YearEstablished:      models.ToPointer(float64(37.94)),
        Country:              models.ToPointer("country2"),
        Description:          "description8",
        Url:                  "url2",
        Image:                "image8",
        HasTradingIncentive:  false,
        TrustScore:           models.ToPointer(float64(65.08)),
        TrustScoreRank:       models.ToPointer(float64(161.9)),
        TradeVolume24HBtc:    float64(155.02),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

