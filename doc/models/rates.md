
# Rates

*This model accepts additional fields of type interface{}.*

## Structure

`Rates`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Currency name |
| `Unit` | `string` | Required | Currency unit symbol |
| `Value` | [`float64`](../../doc/models/precision.md) | Required | Exchange rate value relative to BTC |
| `Type` | `string` | Required | Currency type: crypto, fiat, or commodity |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    rates := models.Rates{
        Name:                 "name4",
        Unit:                 "unit2",
        Value:                float64(198.16),
        Type:                 "type6",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

