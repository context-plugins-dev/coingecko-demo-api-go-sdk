
# Market

Exchange information

*This model accepts additional fields of type interface{}.*

## Structure

`Market`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `*string` | Optional | Exchange name |
| `Identifier` | `*string` | Optional | Exchange identifier |
| `HasTradingIncentive` | `*bool` | Optional | Exchange trading incentive |
| `Logo` | `*string` | Optional | Exchange logo URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    market := models.Market{
        Name:                 models.ToPointer("name0"),
        Identifier:           models.ToPointer("identifier2"),
        HasTradingIncentive:  models.ToPointer(false),
        Logo:                 models.ToPointer("logo6"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

