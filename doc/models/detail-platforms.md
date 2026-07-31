
# Detail Platforms

*This model accepts additional fields of type interface{}.*

## Structure

`DetailPlatforms`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DecimalPlace` | `models.Optional[int]` | Optional | Token decimal place |
| `ContractAddress` | `*string` | Optional | Token contract address |
| `GeckoterminalUrl` | `*string` | Optional | GeckoTerminal URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    detailPlatforms := models.DetailPlatforms{
        DecimalPlace:         models.NewOptional(models.ToPointer(40)),
        ContractAddress:      models.ToPointer("contract_address8"),
        GeckoterminalUrl:     models.ToPointer("geckoterminal_url6"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

