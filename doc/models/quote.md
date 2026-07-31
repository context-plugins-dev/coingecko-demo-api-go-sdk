
# Quote

Quote token metadata

*This model accepts additional fields of type interface{}.*

## Structure

`Quote`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `*string` | Optional | - |
| `Symbol` | `*string` | Optional | - |
| `CoingeckoCoinId` | `models.Optional[string]` | Optional | - |
| `Address` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    quote := models.Quote{
        Name:                 models.ToPointer("name0"),
        Symbol:               models.ToPointer("symbol2"),
        CoingeckoCoinId:      models.NewOptional(models.ToPointer("coingecko_coin_id8")),
        Address:              models.ToPointer("address6"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

