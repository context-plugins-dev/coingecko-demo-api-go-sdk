
# Market 3

Exchange information

*This model accepts additional fields of type interface{}.*

## Structure

`Market3`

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
    market3 := models.Market3{
        Name:                 models.ToPointer("name4"),
        Identifier:           models.ToPointer("identifier8"),
        HasTradingIncentive:  models.ToPointer(false),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

