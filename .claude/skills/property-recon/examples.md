# property-recon: worked example

This is a complete example of this skill's output. Match its structure, depth, and tone. Don't reuse its facts, names, or numbers; every real run uses live data.

## COMPLETE EXAMPLES

### Example 1 — HIGH MOTIVATION (Dallas, TX)

Shows: PropStream layer, code violations via API, data conflicts, foreclosure discovery, IRA-held property.

> Run a property recon on 1234 Example Dr, Dallas, TX 75241.

---

## PROPERTY RECON REPORT
**1234 Example Dr, Dallas, TX 75241**
*Generated: March 8, 2026 | Sources: Redfin (Firecrawl), DCAD Assessor (Chrome), Dallas County Tax Office (Chrome), PropStream (Chrome), Dallas OpenData API, Perplexity web search*

---

### PROPERTY DETAILS
| Field | Data | Source |
|-------|------|--------|
| Owner | EQUITY TRUST CUSTODIAN FBO JANE SAMPLE IRA | DCAD |
| Mailing Address | PO Box 000000, Westlake, OH 44145 | DCAD |
| Property Type | Single-family Residential | DCAD |
| Beds/Baths | 4 / 1 (full), 0 (half) | DCAD |
| Sqft | 1,221 | DCAD |
| Year Built | 1961 | DCAD |
| Lot Size | 7,105 sqft (52ft x 124ft) | DCAD |
| Stories | 1 | DCAD |
| Construction | Frame, Brick Veneer | DCAD |
| Foundation | Slab (DCAD) — Redfin lists Pier & Beam + Slab. Which is correct? | DCAD / Redfin conflict |
| Heating/Cooling | Central Full / Central Full | DCAD |
| Garage | 1 space | Redfin |
| Depreciation | 45% | DCAD |
| Parcel ID | 00000000000000000 | DCAD |

### OWNERSHIP FLAGS
- **ENTITY-OWNED** — held in a self-directed IRA through Equity Trust Company (SDIRA custodian, Westlake OH)
- **OUT-OF-STATE ABSENTEE** — mailing address is Ohio, property is in Dallas TX
- **NOT OWNER-OCCUPIED** — no homestead exemption filed
- **RECENT TRANSFER** — deed transferred 11/13/2025
- **IRA-HELD** — special tax implications (UBIT, prohibited transactions)
- **Beneficial owner:** Jane Sample

### PROPSTREAM DATA
| Field | Data | Source |
|-------|------|--------|
| Document Type | Trustee's Deed | PropStream |
| Sale Amount | ~$19,000 (foreclosure auction) | PropStream |
| Condition | POOR | PropStream |
| Distressed Status | Foreclosure | PropStream |
| Est. Equity | ~$172,000+ | Calculated |

**FORECLOSURE PURCHASE** — not a voluntary sale. Sample's IRA acquired at auction for ~10% of market value.

### PRICE HISTORY
| Date | Event | Price |
|------|-------|-------|
| Nov 13, 2025 | Deed Transfer (Trustee's Deed) | ~$19,000 |
| Oct 7, 2025 | Listing Removed | — |
| Oct 3, 2025 | Price Changed | $139,000 |
| Sep 25, 2025 | Listed | $150,000 |
| Feb 22, 2019 | Sold (prior owner) | $124,900 |

### VALUE ESTIMATE
| Source | Value |
|--------|-------|
| Redfin Estimate | $204,635 |
| County Market Value | $191,010 |
| PropStream Avg Comps | ~$165,000 (reference only) |
| Last listed at | $139,000 (failed to sell) |

**Estimated ARV Range:** $180,000 — $210,000
**ARV Confidence:** LOW-MEDIUM

### TAX STATUS (Dallas County Tax Office — as of March 8, 2026)
**Total Amount Due: $3,348.05 — TAXES OWED**

Taxes were due Jan 31, 2026. Penalty and interest accruing. Not severely delinquent (no prior year debt).

### CODE VIOLATIONS (Dallas OpenData API)
| Case # | Type | Status | Date |
|--------|------|--------|------|
| 17-00268731 | Oversized Vehicle | CLOSED | Jun 6, 2017 |

1 violation on record — resolved same day. No active violations.

### NEIGHBORHOOD INTEL (75241)
| Metric | Data | Source |
|--------|------|--------|
| Median Home Value | $206K-$208K | Zillow |
| Median Sale Price | $260K | Redfin |
| YoY Price Trend | Down 1.9% - 5.6% | Redfin/Zillow |
| Days on Market | 46-53 days | Redfin |
| Rental Rate (4BR) | $1,945 - $2,395/mo | Various |

### MOTIVATION SCORE
| Signal | Points | Status |
|--------|--------|--------|
| Tax delinquent (current year) | +1 | YES — $3,348 owed |
| Absentee owner | +2 | YES — OH PO Box |
| Out-of-state absentee | +3 | YES — Westlake, Ohio |
| Vacant property | +3 | LIKELY — IRA-held, no homestead |
| Entity-owned (IRA) | +1 | YES — Equity Trust FBO |
| Failed listing | +2 | YES — $150K→$139K→pulled |
| Code violations | +2 | NO — 1 closed (2017) |
| **TOTAL** | **9 confirmed** | **HIGH MOTIVATION** |

### QUICK NUMBERS (70% Rule)
```
ARV (conservative):     $190,000
MAO (70%):              $133,000
Estimated Repairs:      $25,000-$35,000 (1961, slab, 45% depreciation, POOR condition)
MAO - Repairs:          $98,000 - $108,000
Target Offer Range:     $95,000 - $110,000
Current owner paid:     ~$19,000 (foreclosure auction)
```

### RECOMMENDED NEXT STEPS
1. **Skip trace Jane Sample** — beneficial IRA owner
2. **Call angle:** "I see you picked up a property at auction in Dallas through your IRA. Taxes are coming due and it needs work — are you looking to move it or hold long-term?"
3. **Offer strategy:** Owner paid ~$19K. Offer $95-110K = 5x+ return on their IRA investment.
4. **IRA note:** All offers go through Equity Trust (custodian). Expect slower process.

---

*Data from DCAD Assessor, Dallas County Tax Office, PropStream, Dallas OpenData, Redfin, and Perplexity as of March 8, 2026. Not a professional appraisal. Verify all data before making offers.*

---

### Example 2 — LOW MOTIVATION (Memphis, TN)

Shows: owner-occupied, taxes current, no code violations portal, honest "skip this lead" verdict.

> Run a property recon on 5678 Sample Rd, Memphis, TN 38118.

---

## PROPERTY RECON REPORT
**5678 Sample Rd, Memphis, TN 38118**
*Generated: March 3, 2026 | Sources: Redfin, Shelby County Assessor (via Chrome), Shelby County Trustee (via Chrome), Perplexity web search*

---

### PROPERTY DETAILS
| Field | Data | Source |
|-------|------|--------|
| Owner | DOE WALTER J | Shelby County Assessor |
| Mailing Address | 5678 Sample Rd, Memphis TN 38118 | Shelby County Assessor |
| Property Type | Single Family Residential | County Records |
| Beds/Baths | 3 / 2 | County Records |
| Sqft | 1,375 (ground floor and total living area) | County Records |
| Year Built | 1974 | County Records |
| Lot Size | 8,059 sqft (0.185 acres) | County Records |
| Stories | 1 | County Records |
| Construction | Brick Veneer | County Records |
| Heat/Cool | Central A/C and Heat | County Records |
| Fireplace | 1 (pre-fab) | County Records |
| Basement | None | County Records |
| Parcel ID | 000000 F00000 | County Records |
| Subdivision | Easthaven Rev Sec D, Lot 492 | County Records |
| Land Appraisal | $14,500 | County Assessor |
| Building Appraisal | $105,000 | County Assessor |
| Total Appraisal | $119,500 | County Assessor |
| Total Assessment | $29,875 | County Assessor |
| Last Sale | 01/20/1994 — $55,000 (Deed ED1793, Warranty Deed) | County Records |

### OWNERSHIP FLAGS
- **OWNER-OCCUPIED** — mailing address matches property address
- **LONG-TERM OWNER** — purchased 1994 (32 years)
- **INDIVIDUAL OWNER** — not an LLC, trust, or corporate entity
- **HIGH EQUITY** — bought at $55K, current appraisal $119.5K, no mortgage on record

### SALES HISTORY
| Date | Price | Deed # | Type |
|------|-------|--------|------|
| 01/20/1994 | $55,000 | ED1793 | Warranty Deed |
| 09/29/1986 | $53,209 | Y52904 | Warranty Deed |
| 09/26/1980 | $49,194 | R83325 | Warranty Deed |
| 01/28/1980 | $44,900 | R18987 | Warranty Deed |

### VALUE ESTIMATE
| Comp | Address | Sale Price | Sqft | $/Sqft | Date |
|------|---------|-----------|------|--------|------|
| 1 | 5690 Sample Rd | $175,000 | 1,269 | $138 | Sep 15, 2025 |
| 2 | 4693 Spring Valley Dr | $160,000 | N/A | N/A | Recent |
| 3 | 4421 English Pecan Cv | $175,000 | N/A | N/A | Recent |
| 4 | 3380 Spring Water Cv | $135,000 | N/A | N/A | Recent |
| 5 | 3644 Trudy Cv | $129,000 | N/A | N/A | Recent |

**Redfin Estimate:** $152,613 — $159,014
**County Appraisal:** $119,500
**Best Comp (same street):** $138/sqft
**Area Median Sale Price:** $138,000 (Dec 2025)
**Estimated ARV Range:** $145,000 — $165,000
**ARV Confidence:** LOW-MODERATE (1 tight comp with full data, others missing sqft)

### TAX STATUS (Shelby County Trustee — as of March 3, 2026)
**Tax Due: $0.00 | Interest: $0.00 | Total Due: $0.00 — CURRENT**

| Year | Tax Due | Interest | Fees | Total Due | Assessment |
|------|---------|----------|------|-----------|-----------|
| 2025 | $0.00 | $0.00 | $0.00 | $0.00 | 29,875 |
| 2024 | $0.00 | $0.00 | $0.00 | $0.00 | 18,475 |
| 2023 | $0.00 | $0.00 | $0.00 | $0.00 | 18,475 |
| 2022 | $0.00 | $0.00 | $0.00 | $0.00 | 18,475 |
| 2021 | $0.00 | $0.00 | $0.00 | $0.00 | 18,475 |
| 2020 | $0.00 | $0.00 | $0.00 | $0.00 | 14,375 |

Taxes paid in full every year back to 2016 — clean record, no delinquency.

### CODE VIOLATIONS
- **COULD NOT CHECK ONLINE** — City of Memphis has no public code violation search portal
- To check: Call Memphis Code Enforcement at 901-636-7464 or dial 311

### NEIGHBORHOOD INTEL (38118)
| Metric | Data | Source |
|--------|------|--------|
| Median Home Value | $120,618 — $121,916 | Zillow |
| Median Sale Price | $138,000 | Redfin (Dec 2025) |
| Avg Days on Market | 24 days | Redfin |
| YoY Price Trend | +7.3% (Zillow) | Conflicting sources |
| Sale-to-List Ratio | 93.9% | Redfin |
| Market Type | Seller's market | Redfin |
| Rental Rate (3BR) | $1,200 — $1,500/mo | Redfin, Realtor.com |
| Flood Risk | Present — check FEMA + First Street Foundation for parcel-specific | firststreet.org |
| Investor Activity | Active — affordable price point attracts buy-and-hold | Multiple sources |

### MOTIVATION SCORE

| Signal | Points | Status |
|--------|--------|--------|
| Tax delinquent | +3 | **NO** — taxes current |
| Absentee owner | +2 | **NO** — owner-occupied |
| Out-of-state absentee | +3 | **NO** |
| Long-term owner (32 years) | +2 | **YES** |
| Vacant property | +3 | **NO** — owner lives there |
| Code violations | +2 | Unknown — phone check needed |
| Liens on property | +2 | Unknown — recorder check needed |
| Entity-owned (LLC/Trust) | +1 | **NO** — individual |
| Pre-foreclosure (lis pendens) | +4 | Unlikely given clean tax record |
| **TOTAL** | **2 confirmed** | **LOW MOTIVATION** |

### QUICK NUMBERS (70% Rule)
```
Redfin Estimate:        $155,000 (midpoint)
MAO (70%):              $108,500
Estimated Repairs:      $15,000-$25,000 (cosmetic, 1974 build)
MAO - Repairs:          $83,500 - $93,500
Target Offer Range:     $80,000 - $90,000
Assignment Fee at $90K: $10,000-$20,000 depending on buyer
```

### RECOMMENDED NEXT STEPS
1. **Low-priority lead** — owner-occupied, taxes current, no obvious distress signals
2. **If pursuing anyway:** Skip trace Walter J Doe at the Sample Rd address
3. **Only angle:** Long-term owner (32 years) may be thinking about retirement/downsizing — but no urgency
4. **Better use of time:** Focus on leads with higher motivation scores (absentee, delinquent, vacant)

---

*Data sourced from Redfin, Shelby County Assessor, Shelby County Trustee, and Perplexity web search as of March 3, 2026. Not a professional appraisal. Verify all data before making offers. County records may not reflect recent changes.*
