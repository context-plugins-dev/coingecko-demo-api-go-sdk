
# Version

Token list version

*This model accepts additional fields of type interface{}.*

## Structure

`Version`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Major` | [`*float64`](../../doc/models/precision.md) | Optional | Major version |
| `Minor` | [`*float64`](../../doc/models/precision.md) | Optional | Minor version |
| `Patch` | [`*float64`](../../doc/models/precision.md) | Optional | Patch version |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    version := models.Version{
        Major:                models.ToPointer(float64(131.98)),
        Minor:                models.ToPointer(float64(74.22)),
        Patch:                models.ToPointer(float64(252.26)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

