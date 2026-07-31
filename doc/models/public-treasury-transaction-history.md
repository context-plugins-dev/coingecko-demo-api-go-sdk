
# Public Treasury Transaction History

*This model accepts additional fields of type interface{}.*

## Structure

`PublicTreasuryTransactionHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transactions` | [`[]models.Transaction`](../../doc/models/transaction.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    publicTreasuryTransactionHistory := models.PublicTreasuryTransactionHistory{
        Transactions:         []models.Transaction{
            models.Transaction{
                Date:                 float64(179.84),
                SourceUrl:            "source_url4",
                CoinId:               "coin_id4",
                Type:                 models.Type_Buy,
                HoldingNetChange:     float64(83.92),
                TransactionValueUsd:  float64(76.14),
                HoldingBalance:       float64(18.6),
                AverageEntryValueUsd: float64(169.46),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

