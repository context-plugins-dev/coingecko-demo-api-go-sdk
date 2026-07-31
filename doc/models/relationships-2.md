
# Relationships 2

*This model accepts additional fields of type interface{}.*

## Structure

`Relationships2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Pool` | [`*models.Pool2`](../../doc/models/pool-2.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    relationships2 := models.Relationships2{
        Pool:                 models.ToPointer(models.Pool2{
            Data:                 models.ToPointer(models.Data5{
                Id:                   models.ToPointer("id0"),
                Type:                 models.ToPointer("type0"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            }),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

