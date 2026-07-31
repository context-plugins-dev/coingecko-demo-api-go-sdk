
# Price Change Percentage

Price change percentage over various timeframes

*This model accepts additional fields of type interface{}.*

## Structure

`PriceChangePercentage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `M5` | `*string` | Optional | - |
| `M15` | `*string` | Optional | - |
| `M30` | `*string` | Optional | - |
| `H1` | `*string` | Optional | - |
| `H6` | `*string` | Optional | - |
| `H24` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    priceChangePercentage := models.PriceChangePercentage{
        M5:                   models.ToPointer("m50"),
        M15:                  models.ToPointer("m156"),
        M30:                  models.ToPointer("m306"),
        H1:                   models.ToPointer("h10"),
        H6:                   models.ToPointer("h62"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

