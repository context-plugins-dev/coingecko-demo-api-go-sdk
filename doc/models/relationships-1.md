
# Relationships 1

*This model accepts additional fields of type interface{}.*

## Structure

`Relationships1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Network` | [`*models.Network`](../../doc/models/network.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    relationships1 := models.Relationships1{
        Network:              models.ToPointer(models.Network{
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

