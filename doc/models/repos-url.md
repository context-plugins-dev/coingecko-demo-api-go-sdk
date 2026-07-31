
# Repos Url

Repository URL

*This model accepts additional fields of type interface{}.*

## Structure

`ReposUrl`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Github` | `[]string` | Optional | GitHub repository URL |
| `Bitbucket` | `[]string` | Optional | Bitbucket repository URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    reposUrl := models.ReposUrl{
        Github:               []string{
            "github3",
            "github4",
        },
        Bitbucket:            []string{
            "bitbucket1",
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

