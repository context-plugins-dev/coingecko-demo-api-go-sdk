
# Attributes 8

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BaseTokenAddress` | `*string` | Optional | Base token contract address |
| `QuoteTokenAddress` | `*string` | Optional | Quote token contract address |
| `QuoteTokenAddresses` | `[]string` | Optional | Quote token contract addresses, present for pools with more than 2 tokens |
| `SentimentVotePositivePercentage` | [`*float64`](../../doc/models/precision.md) | Optional | GeckoTerminal community positive sentiment vote percentage |
| `SentimentVoteNegativePercentage` | [`*float64`](../../doc/models/precision.md) | Optional | GeckoTerminal community negative sentiment vote percentage |
| `CommunitySusReport` | `*int` | Optional | GeckoTerminal community suspicious reports count |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes8 := models.Attributes8{
        BaseTokenAddress:                models.ToPointer("base_token_address8"),
        QuoteTokenAddress:               models.ToPointer("quote_token_address2"),
        QuoteTokenAddresses:             []string{
            "quote_token_addresses9",
            "quote_token_addresses0",
        },
        SentimentVotePositivePercentage: models.ToPointer(float64(162.76)),
        SentimentVoteNegativePercentage: models.ToPointer(float64(222.78)),
        AdditionalProperties:            map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

