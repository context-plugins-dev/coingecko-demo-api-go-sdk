
# Relationships 6

Related resources

*This model accepts additional fields of type interface{}.*

## Structure

`Relationships6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BaseToken` | [`*models.BaseToken`](../../doc/models/base-token.md) | Optional | - |
| `QuoteToken` | [`*models.QuoteToken`](../../doc/models/quote-token.md) | Optional | - |
| `Network` | [`*models.Network`](../../doc/models/network.md) | Optional | - |
| `Dex` | [`*models.Dex`](../../doc/models/dex.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    relationships6 := models.Relationships6{
        BaseToken:            models.ToPointer(models.BaseToken{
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
        QuoteToken:           models.ToPointer(models.QuoteToken{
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
        Dex:                  models.ToPointer(models.Dex{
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

