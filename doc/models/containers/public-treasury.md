
# Public Treasury

## Class Name

`PublicTreasury`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`models.CompanyTreasury`](../../../doc/models/company-treasury.md) | models.PublicTreasuryContainer.FromCompanyTreasury(models.CompanyTreasury companyTreasury) |
| [`models.GovernmentTreasury`](../../../doc/models/government-treasury.md) | models.PublicTreasuryContainer.FromGovernmentTreasury(models.GovernmentTreasury governmentTreasury) |

## models.CompanyTreasury

### Initialization Code

#### Example

```go
value := models.PublicTreasuryContainer.FromCompanyTreasury(models.CompanyTreasury{
    TotalHoldings:        float64(108.16),
    TotalValueUsd:        float64(48.48),
    MarketCapDominance:   float64(226.16),
    Companies:            []models.Company{
        models.Company{
            Name:                    "name2",
            Symbol:                  models.ToPointer("symbol4"),
            Country:                 "country6",
            TotalHoldings:           float64(92.32),
            TotalEntryValueUsd:      float64(132.18),
            TotalCurrentValueUsd:    float64(9.16),
            PercentageOfTotalSupply: float64(23.92),
        },
    },
})
```

## models.GovernmentTreasury

### Initialization Code

#### Example

```go
value := models.PublicTreasuryContainer.FromGovernmentTreasury(models.GovernmentTreasury{
    TotalHoldings:        float64(165.3),
    TotalValueUsd:        float64(8.66),
    MarketCapDominance:   float64(169.02),
    Governments:          []models.Government{
        models.Government{
            Name:                    "name4",
            Symbol:                  models.ToPointer("symbol4"),
            Country:                 "country8",
            TotalHoldings:           float64(170.96),
            TotalEntryValueUsd:      float64(124.9),
            TotalCurrentValueUsd:    float64(254.12),
            PercentageOfTotalSupply: float64(16.64),
        },
    },
})
```

