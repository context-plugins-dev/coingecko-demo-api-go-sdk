
# Status Update

*This model accepts additional fields of type interface{}.*

## Structure

`StatusUpdate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `*string` | Optional | Status update description |
| `Category` | `*string` | Optional | Status update category |
| `CreatedAt` | `*string` | Optional | Status update creation time |
| `User` | `*string` | Optional | Status update user |
| `UserTitle` | `*string` | Optional | Status update user title |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    statusUpdate := models.StatusUpdate{
        Description:          models.ToPointer("description0"),
        Category:             models.ToPointer("category8"),
        CreatedAt:            models.ToPointer("created_at8"),
        User:                 models.ToPointer("user0"),
        UserTitle:            models.ToPointer("user_title4"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

