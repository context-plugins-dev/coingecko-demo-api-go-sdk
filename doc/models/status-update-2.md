
# Status Update 2

*This model accepts additional fields of type interface{}.*

## Structure

`StatusUpdate2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `*string` | Optional | Status update description |
| `Category` | `*string` | Optional | Status update category |
| `CreatedAt` | `*string` | Optional | Status update creation time |
| `User` | `*string` | Optional | Status update user |
| `UserTitle` | `*string` | Optional | Status update user title |
| `Pin` | `*bool` | Optional | Whether status update is pinned |
| `Project` | [`*models.Project`](../../doc/models/project.md) | Optional | Project information |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    statusUpdate2 := models.StatusUpdate2{
        Description:          models.ToPointer("description2"),
        Category:             models.ToPointer("category0"),
        CreatedAt:            models.ToPointer("created_at0"),
        User:                 models.ToPointer("user2"),
        UserTitle:            models.ToPointer("user_title6"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

