
# Relationships 3

*This model accepts additional fields of type interface{}.*

## Structure

`Relationships3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TopPools` | [`*models.TopPools`](../../doc/models/top-pools.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    relationships3 := models.Relationships3{
        TopPools:             models.ToPointer(models.TopPools{
            Data:                 []models.Data5{
                models.Data5{
                    Id:                   models.ToPointer("id0"),
                    Type:                 models.ToPointer("type0"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
                models.Data5{
                    Id:                   models.ToPointer("id0"),
                    Type:                 models.ToPointer("type0"),
                    AdditionalProperties: map[string]interface{}{
                        "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                    },
                },
            },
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

