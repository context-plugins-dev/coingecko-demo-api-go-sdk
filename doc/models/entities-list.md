
# Entities List

*This model accepts additional fields of type interface{}.*

## Structure

`EntitiesList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Entity ID |
| `Symbol` | `string` | Required | Ticker symbol of public company |
| `Name` | `string` | Required | Entity name |
| `Country` | `string` | Required | Country code |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    entitiesList := models.EntitiesList{
        Id:                   "id4",
        Symbol:               "symbol4",
        Name:                 "name4",
        Country:              "country8",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

