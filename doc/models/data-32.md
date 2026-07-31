
# Data 32

*This model accepts additional fields of type interface{}.*

## Structure

`Data32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | DEX identifier |
| `Type` | `string` | Required | Resource type |
| `Attributes` | [`models.Attributes17`](../../doc/models/attributes-17.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data32 := models.Data32{
        Id:                   "id2",
        Type:                 "type2",
        Attributes:           models.Attributes17{
            Name:                 "name4",
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

