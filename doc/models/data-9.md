
# Data 9

*This model accepts additional fields of type interface{}.*

## Structure

`Data9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Request ID |
| `Type` | `string` | Required | Resource type |
| `Attributes` | [`models.Attributes4`](../../doc/models/attributes-4.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    data9 := models.Data9{
        Id:                   "id4",
        Type:                 "type6",
        Attributes:           models.Attributes4{
            OhlcvList:            [][]float64{
                {
                    float64(68.6),
                },
            },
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

