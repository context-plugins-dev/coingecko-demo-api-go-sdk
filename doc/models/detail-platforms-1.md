
# Detail Platforms 1

*This model accepts additional fields of type interface{}.*

## Structure

`DetailPlatforms1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DecimalPlace` | `models.Optional[int]` | Optional | Token decimal place |
| `ContractAddress` | `*string` | Optional | Token contract address |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    detailPlatforms1 := models.DetailPlatforms1{
        DecimalPlace:         models.NewOptional(models.ToPointer(126)),
        ContractAddress:      models.ToPointer("contract_address0"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

