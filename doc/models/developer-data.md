
# Developer Data

Developer activity data

*This model accepts additional fields of type interface{}.*

## Structure

`DeveloperData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Forks` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Repository forks |
| `Stars` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Repository stars |
| `Subscribers` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Repository subscribers |
| `TotalIssues` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Total issues |
| `ClosedIssues` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Closed issues |
| `PullRequestsMerged` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Pull requests merged |
| `PullRequestContributors` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Pull request contributors |
| `CodeAdditionsDeletions4Weeks` | [`*models.CodeAdditionsDeletions4Weeks`](../../doc/models/code-additions-deletions-4-weeks.md) | Optional | Code additions and deletions in the last 4 weeks |
| `CommitCount4Weeks` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Commit count in the last 4 weeks |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    developerData := models.DeveloperData{
        Forks:                        models.NewOptional(models.ToPointer(float64(3.36))),
        Stars:                        models.NewOptional(models.ToPointer(float64(199.86))),
        Subscribers:                  models.NewOptional(models.ToPointer(float64(240.92))),
        TotalIssues:                  models.NewOptional(models.ToPointer(float64(136.08))),
        ClosedIssues:                 models.NewOptional(models.ToPointer(float64(187.12))),
        AdditionalProperties:         map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

