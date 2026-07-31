
# Code Additions Deletions 4 Weeks

Code additions and deletions in the last 4 weeks

*This model accepts additional fields of type interface{}.*

## Structure

`CodeAdditionsDeletions4Weeks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Additions` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Lines added |
| `Deletions` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Lines deleted |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    codeAdditionsDeletions4Weeks := models.CodeAdditionsDeletions4Weeks{
        Additions:            models.NewOptional(models.ToPointer(float64(38.62))),
        Deletions:            models.NewOptional(models.ToPointer(float64(85.98))),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

