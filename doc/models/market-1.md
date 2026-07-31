
# Market 1

Ticker exchange

*This model accepts additional fields of type interface{}.*

## Structure

`Market1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `*string` | Optional | Exchange name |
| `Identifier` | `*string` | Optional | Exchange identifier |
| `HasTradingIncentive` | `*bool` | Optional | Exchange trading incentive |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    market1 := models.Market1{
        Name:                 models.ToPointer("name6"),
        Identifier:           models.ToPointer("identifier6"),
        HasTradingIncentive:  models.ToPointer(false),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

