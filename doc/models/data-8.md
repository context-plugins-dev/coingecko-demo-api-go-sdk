
# Data 8

*This model accepts additional fields of type interface{}.*

## Structure

`Data8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Trade identifier |
| `Type` | `string` | Required | Resource type |
| `Attributes` | [`models.Attributes3`](../../doc/models/attributes-3.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data8 := models.Data8{
        Id:                   "id4",
        Type:                 "type6",
        Attributes:           models.Attributes3{
            BlockNumber:              184,
            TxHash:                   "tx_hash2",
            TxFromAddress:            "tx_from_address4",
            FromTokenAmount:          "from_token_amount6",
            ToTokenAmount:            "to_token_amount0",
            PriceFromInCurrencyToken: "price_from_in_currency_token0",
            PriceToInCurrencyToken:   "price_to_in_currency_token8",
            PriceFromInUsd:           "price_from_in_usd4",
            PriceToInUsd:             "price_to_in_usd8",
            BlockTimestamp:           "block_timestamp4",
            Kind:                     "kind2",
            VolumeInUsd:              "volume_in_usd2",
            FromTokenAddress:         "from_token_address8",
            ToTokenAddress:           "to_token_address8",
            AdditionalProperties:     map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

