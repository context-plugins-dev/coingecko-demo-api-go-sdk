
# Exchange

*This model accepts additional fields of type interface{}.*

## Structure

`Exchange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Exchange ID |
| `Name` | `string` | Required | Exchange name |
| `MarketType` | `string` | Required | Exchange market type |
| `Thumb` | `string` | Required | Exchange thumb image URL |
| `Large` | `string` | Required | Exchange large image URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    exchange := models.Exchange{
        Id:                   "id4",
        Name:                 "name4",
        MarketType:           "market_type0",
        Thumb:                "thumb2",
        Large:                "large6",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

