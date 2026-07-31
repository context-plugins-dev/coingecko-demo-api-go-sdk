
# Transaction

*This model accepts additional fields of type interface{}.*

## Structure

`Transaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Date` | [`float64`](../../doc/models/precision.md) | Required | Transaction date in UNIX timestamp |
| `SourceUrl` | `string` | Required | Source document URL |
| `CoinId` | `string` | Required | Coin ID |
| `Type` | [`models.Type`](../../doc/models/type.md) | Required | Transaction type |
| `HoldingNetChange` | [`float64`](../../doc/models/precision.md) | Required | Net change in holdings after the transaction |
| `TransactionValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Transaction value in USD |
| `HoldingBalance` | [`float64`](../../doc/models/precision.md) | Required | Total holding balance after the transaction |
| `AverageEntryValueUsd` | [`float64`](../../doc/models/precision.md) | Required | Average entry value in USD after the transaction |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    transaction := models.Transaction{
        Date:                 float64(74.66),
        SourceUrl:            "source_url6",
        CoinId:               "coin_id4",
        Type:                 models.Type_Buy,
        HoldingNetChange:     float64(170.58),
        TransactionValueUsd:  float64(77.64),
        HoldingBalance:       float64(20.1),
        AverageEntryValueUsd: float64(85.04),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

