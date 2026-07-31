
# Code Additions Deletions 4 Weeks 1

Code additions and deletions in 4 weeks

*This model accepts additional fields of type interface{}.*

## Structure

`CodeAdditionsDeletions4Weeks1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Additions` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Deletions` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    codeAdditionsDeletions4Weeks1 := models.CodeAdditionsDeletions4Weeks1{
        Additions:            models.ToPointer(float64(199.92)),
        Deletions:            models.ToPointer(float64(75.32)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

