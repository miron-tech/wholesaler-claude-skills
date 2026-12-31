# comp-analyzer: worked example

This is a complete example of this skill's output. Match its structure, depth, and tone. Don't reuse its facts, names, or numbers; every real run uses live data.

## COMPLETE EXAMPLE

### Example Input:
> Run comps for 2847 Poplar Ave, Memphis, TN 38112. 3/2, 1,450 sqft, built 1955. Brick ranch. Needs full rehab — roof, HVAC, kitchen, both baths, flooring, paint. Estimated repairs $50K-$65K. I'm trying to make an offer.

### Example Output:

---

## COMP ANALYSIS: 2847 Poplar Ave, Memphis, TN 38112

**Subject Property:** 3/2 | 1,450 sqft | Built 1955 | Brick Ranch
**Condition:** Full rehab needed
**Search Parameters:** 1 mile radius | Last 90 days | 3/2 SFR | Renovated condition

---

### COMPARABLE SALES

| # | Address | Sale Price | Sqft | $/Sqft | Beds/Bath | Built | Condition | DOM | Date | Distance | Source |
|---|---------|-----------|------|--------|-----------|-------|-----------|-----|------|----------|--------|
| 1 | 2903 Cowden Ave | $172,000 | 1,380 | $125 | 3/2 | 1958 | Fully renovated | 22 | 45 days ago | 0.3 mi | Zillow |
| 2 | 2760 Poplar Ave | $185,000 | 1,520 | $122 | 3/2 | 1952 | Fully renovated | 18 | 30 days ago | 0.2 mi | Zillow |
| 3 | 3015 Central Ave | $168,000 | 1,400 | $120 | 3/2 | 1960 | Renovated (no new roof) | 35 | 60 days ago | 0.4 mi | Redfin |
| 4 | 2880 Autumn Ave | $192,000 | 1,600 | $120 | 3/2 | 1955 | Fully renovated + addition | 14 | 25 days ago | 0.3 mi | County records |
| 5 | 2790 Walnut Grove | $158,000 | 1,350 | $117 | 3/1 | 1957 | Renovated | 28 | 55 days ago | 0.5 mi | Zillow |

### ADJUSTMENTS

| Comp | Raw $/sqft | Adjustments | Adjusted $/sqft |
|------|-----------|-------------|----------------|
| 1 - Cowden | $125 | None — very comparable | $125 |
| 2 - Poplar | $122 | -$2 (70 sqft larger) | $120 |
| 3 - Central | $120 | +$3 (no new roof — subject will have one post-rehab) | $123 |
| 4 - Autumn | $120 | -$5 (has addition, 150 sqft larger, slightly inflated) | $115 |
| 5 - Walnut Grove | $117 | +$5 (only 3/1, subject is 3/2) | $122 |

**Removing outliers:** Drop Comp 4 (highest adjusted) and Comp 5 (lowest raw — also only 3/1)

**Remaining comps average adjusted $/sqft:** ($125 + $120 + $123) / 3 = **$122.67**

### ARV ESTIMATE

```
ARV = $122.67/sqft x 1,450 sqft = $177,871
Rounded: $178,000
```

**Cross-reference:**
- Zillow Zestimate: $105,000 (as-is — not relevant for ARV)
- Redfin Estimate: $112,000 (as-is)
- Median $/sqft in 38112 (renovated): $118-125

**ARV CONFIDENCE: HIGH**
- 5 comps found, 3 used after filtering
- All within 0.5 mi and 60 days
- Tight $/sqft range ($120-$125)
- Consistent with area medians

### ARV: $178,000

---

### DEAL ANALYSIS (70% Rule)

```
ARV:                        $178,000
70% of ARV:                 $124,600
Repairs (high estimate):    -$65,000
Assignment fee:             -$10,000
───────────────────────────────────────
MAX ALLOWABLE OFFER:        $49,600
Round: $50,000

Using low repair estimate ($50K):
MAO:                        $64,600
Round: $65,000
```

**Offer range: $50,000 - $65,000** depending on your confidence in repair costs.

**Recommended offer: $52,000-$55,000** — leaves room for $10K+ fee even with high repair estimate.

---

### MARKET CONTEXT
- 38112 is an active investor market — flippers and buy-and-hold
- Average DOM for renovated homes: 22 days (fast market)
- Rental rate (3/2 renovated): $1,350-$1,500/month
- Year-over-year appreciation: ~5%
- Multiple flips in progress in the immediate area

---

*This comp analysis is based on publicly available data from Zillow, Redfin, and county records. It is not a professional appraisal. Values are estimates and may differ from actual market outcomes. Always verify comps independently before making final offers.*
