
# Quote Token

*This model accepts additional fields of type interface{}.*

## Structure

`QuoteToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`*models.Data5`](../../doc/models/data-5.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    quoteToken := models.QuoteToken{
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
    }

}
```

