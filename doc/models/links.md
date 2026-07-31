
# Links

Links

*This model accepts additional fields of type interface{}.*

## Structure

`Links`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Homepage` | `[]string` | Optional | Website URL |
| `Whitepaper` | `*string` | Optional | Whitepaper URL |
| `BlockchainSite` | `[]string` | Optional | Block explorer URL |
| `OfficialForumUrl` | `[]string` | Optional | Official forum URL |
| `ChatUrl` | `[]string` | Optional | Chat URL |
| `AnnouncementUrl` | `[]string` | Optional | Announcement URL |
| `SnapshotUrl` | `models.Optional[string]` | Optional | Snapshot URL |
| `TwitterScreenName` | `*string` | Optional | Twitter handle |
| `FacebookUsername` | `*string` | Optional | Facebook username |
| `BitcointalkThreadIdentifier` | `models.Optional[int]` | Optional | Bitcointalk thread identifier |
| `TelegramChannelIdentifier` | `*string` | Optional | Telegram channel identifier |
| `SubredditUrl` | `*string` | Optional | Subreddit URL |
| `ReposUrl` | [`*models.ReposUrl`](../../doc/models/repos-url.md) | Optional | Repository URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    links := models.Links{
        Homepage:                    []string{
            "homepage8",
            "homepage9",
            "homepage0",
        },
        Whitepaper:                  models.ToPointer("whitepaper2"),
        BlockchainSite:              []string{
            "blockchain_site1",
            "blockchain_site2",
            "blockchain_site3",
        },
        OfficialForumUrl:            []string{
            "official_forum_url8",
            "official_forum_url9",
        },
        ChatUrl:                     []string{
            "chat_url2",
        },
        AdditionalProperties:        map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```

