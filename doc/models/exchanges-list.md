
# Exchanges List

*This model accepts additional fields of type interface{}.*

## Structure

`ExchangesList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Exchange ID |
| `Name` | `string` | Required | Exchange name |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    exchangesList := models.ExchangesList{
        Id:                   "id8",
        Name:                 "name8",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

