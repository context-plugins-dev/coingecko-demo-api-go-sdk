
# Derivatives Exchanges List

*This model accepts additional fields of type interface{}.*

## Structure

`DerivativesExchangesList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Derivatives exchange ID |
| `Name` | `string` | Required | Derivatives exchange name |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    derivativesExchangesList := models.DerivativesExchangesList{
        Id:                   "id6",
        Name:                 "name6",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

