
# Derivatives Ticker

*This model accepts additional fields of type interface{}.*

## Structure

`DerivativesTicker`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Market` | `string` | Required | Derivative market name |
| `Symbol` | `string` | Required | Derivative ticker symbol |
| `IndexId` | `string` | Required | Derivative underlying asset |
| `Price` | `string` | Required | Derivative ticker price |
| `PricePercentageChange24H` | [`float64`](../../doc/models/precision.md) | Required | Derivative ticker price percentage change in 24 hours |
| `ContractType` | `string` | Required | Derivative contract type |
| `Index` | [`float64`](../../doc/models/precision.md) | Required | Derivative underlying asset price |
| `Basis` | [`float64`](../../doc/models/precision.md) | Required | Difference of derivative price and index price |
| `Spread` | [`float64`](../../doc/models/precision.md) | Required | Derivative bid-ask spread |
| `FundingRate` | [`float64`](../../doc/models/precision.md) | Required | Derivative funding rate |
| `OpenInterest` | [`float64`](../../doc/models/precision.md) | Required | Derivative open interest |
| `Volume24H` | [`float64`](../../doc/models/precision.md) | Required | Derivative trading volume in 24 hours |
| `LastTradedAt` | [`float64`](../../doc/models/precision.md) | Required | Derivative last traded time in UNIX timestamp |
| `ExpiredAt` | [`*float64`](../../doc/models/precision.md) | Required | Derivative expiry time in UNIX timestamp |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    derivativesTicker := models.DerivativesTicker{
        Market:                   "market6",
        Symbol:                   "symbol8",
        IndexId:                  "index_id8",
        Price:                    "price4",
        PricePercentageChange24H: float64(93.9),
        ContractType:             "contract_type4",
        Index:                    float64(59.38),
        Basis:                    float64(188.56),
        Spread:                   float64(29.56),
        FundingRate:              float64(102.52),
        OpenInterest:             float64(99.34),
        Volume24H:                float64(122.52),
        LastTradedAt:             float64(149.68),
        ExpiredAt:                models.ToPointer(float64(227.26)),
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

