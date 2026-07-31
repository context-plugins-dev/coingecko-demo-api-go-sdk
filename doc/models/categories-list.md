
# Categories List

*This model accepts additional fields of type interface{}.*

## Structure

`CategoriesList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryId` | `string` | Required | Category ID |
| `Name` | `string` | Required | Category name |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    categoriesList := models.CategoriesList{
        CategoryId:           "category_id0",
        Name:                 "name8",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

