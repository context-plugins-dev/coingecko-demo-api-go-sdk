
# Attributes 3

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BlockNumber` | `int` | Required | Block number of the trade |
| `TxHash` | `string` | Required | Transaction hash |
| `TxFromAddress` | `string` | Required | Transaction sender address |
| `FromTokenAmount` | `string` | Required | Amount of token sent |
| `ToTokenAmount` | `string` | Required | Amount of token received |
| `PriceFromInCurrencyToken` | `string` | Required | Price of from-token in currency token |
| `PriceToInCurrencyToken` | `string` | Required | Price of to-token in currency token |
| `PriceFromInUsd` | `string` | Required | Price of from-token in USD |
| `PriceToInUsd` | `string` | Required | Price of to-token in USD |
| `BlockTimestamp` | `string` | Required | Block timestamp |
| `Kind` | `string` | Required | Trade kind (buy or sell) |
| `VolumeInUsd` | `string` | Required | Trade volume in USD |
| `FromTokenAddress` | `string` | Required | From-token contract address |
| `ToTokenAddress` | `string` | Required | To-token contract address |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes3 := models.Attributes3{
        BlockNumber:              172,
        TxHash:                   "tx_hash4",
        TxFromAddress:            "tx_from_address8",
        FromTokenAmount:          "from_token_amount0",
        ToTokenAmount:            "to_token_amount6",
        PriceFromInCurrencyToken: "price_from_in_currency_token4",
        PriceToInCurrencyToken:   "price_to_in_currency_token2",
        PriceFromInUsd:           "price_from_in_usd8",
        PriceToInUsd:             "price_to_in_usd2",
        BlockTimestamp:           "block_timestamp8",
        Kind:                     "kind6",
        VolumeInUsd:              "volume_in_usd4",
        FromTokenAddress:         "from_token_address2",
        ToTokenAddress:           "to_token_address2",
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

