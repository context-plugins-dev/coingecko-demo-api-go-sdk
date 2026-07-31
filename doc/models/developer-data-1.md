
# Developer Data 1

Developer data

*This model accepts additional fields of type interface{}.*

## Structure

`DeveloperData1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Forks` | [`*float64`](../../doc/models/precision.md) | Optional | Repository forks |
| `Stars` | [`*float64`](../../doc/models/precision.md) | Optional | Repository stars |
| `Subscribers` | [`*float64`](../../doc/models/precision.md) | Optional | Repository subscribers |
| `TotalIssues` | [`*float64`](../../doc/models/precision.md) | Optional | Repository total issues |
| `ClosedIssues` | [`*float64`](../../doc/models/precision.md) | Optional | Repository closed issues |
| `PullRequestsMerged` | [`*float64`](../../doc/models/precision.md) | Optional | Repository pull requests merged |
| `PullRequestContributors` | [`*float64`](../../doc/models/precision.md) | Optional | Repository pull request contributors |
| `CodeAdditionsDeletions4Weeks` | [`*models.CodeAdditionsDeletions4Weeks1`](../../doc/models/code-additions-deletions-4-weeks-1.md) | Optional | Code additions and deletions in 4 weeks |
| `CommitCount4Weeks` | [`*float64`](../../doc/models/precision.md) | Optional | Repository commit count in 4 weeks |
| `Last4WeeksCommitActivitySeries` | [`[]float64`](../../doc/models/precision.md) | Optional | Repository last 4 weeks commit activity series |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    developerData1 := models.DeveloperData1{
        Forks:                          models.ToPointer(float64(43.76)),
        Stars:                          models.ToPointer(float64(152.74)),
        Subscribers:                    models.ToPointer(float64(193.8)),
        TotalIssues:                    models.ToPointer(float64(88.96)),
        ClosedIssues:                   models.ToPointer(float64(140)),
        AdditionalProperties:           map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

