
# Transactions

Transaction counts over various timeframes

*This model accepts additional fields of type interface{}.*

## Structure

`Transactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `M5` | [`*models.M5`](../../doc/models/m5.md) | Optional | - |
| `M15` | [`*models.M5`](../../doc/models/m5.md) | Optional | - |
| `M30` | [`*models.M5`](../../doc/models/m5.md) | Optional | - |
| `H1` | [`*models.H1`](../../doc/models/h1.md) | Optional | - |
| `H6` | [`*models.H1`](../../doc/models/h1.md) | Optional | - |
| `H24` | [`*models.H1`](../../doc/models/h1.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    transactions := models.Transactions{
        M5:                   models.ToPointer(models.M5{
            Buys:                 models.ToPointer(154),
            Sells:                models.ToPointer(38),
            Buyers:               models.ToPointer(224),
            Sellers:              models.ToPointer(100),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        M15:                  models.ToPointer(models.M5{
            Buys:                 models.ToPointer(240),
            Sells:                models.ToPointer(100),
            Buyers:               models.ToPointer(106),
            Sellers:              models.ToPointer(38),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        M30:                  models.ToPointer(models.M5{
            Buys:                 models.ToPointer(172),
            Sells:                models.ToPointer(32),
            Buyers:               models.ToPointer(38),
            Sellers:              models.ToPointer(226),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        H1:                   models.ToPointer(models.H1{
            Buys:                 models.ToPointer(216),
            Sells:                models.ToPointer(76),
            Buyers:               models.ToPointer(82),
            Sellers:              models.ToPointer(14),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        H6:                   models.ToPointer(models.H1{
            Buys:                 models.ToPointer(32),
            Sells:                models.ToPointer(148),
            Buyers:               models.ToPointer(154),
            Sellers:              models.ToPointer(170),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

