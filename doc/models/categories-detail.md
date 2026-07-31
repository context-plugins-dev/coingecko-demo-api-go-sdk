
# Categories Detail

*This model accepts additional fields of type interface{}.*

## Structure

`CategoriesDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `*string` | Optional | Category ID |
| `Name` | `*string` | Optional | Category name |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    categoriesDetail := models.CategoriesDetail{
        Id:                   models.ToPointer("id6"),
        Name:                 models.ToPointer("name6"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

