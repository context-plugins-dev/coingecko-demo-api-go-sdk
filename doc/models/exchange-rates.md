
# Exchange Rates

*This model accepts additional fields of type interface{}.*

## Structure

`ExchangeRates`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Rates` | [`map[string]models.Rates`](../../doc/models/rates.md) | Required | Exchange rates keyed by currency code |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    exchangeRates := models.ExchangeRates{
        Rates:                map[string]models.Rates{
            "key0": models.Rates{
                Name:                 "name4",
                Unit:                 "unit2",
                Value:                float64(198.16),
                Type:                 "type6",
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

