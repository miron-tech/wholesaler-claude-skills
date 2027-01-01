---
name: preforeclosure-scout
description: "Pull pre-foreclosure filings from county records and filter them down to the 10-20% worth your time. Applies equity filter (40%+ required), then stacks motivation filters: single on title, owner 50+, owned 10+ years, deceased owner, probate filed, vacant property. Scores survivors and outputs a ranked lead list. Use when you want to work a pre-foreclosure list instead of a single address. Feeds directly into /property-recon for the top leads."
---

# Pre-Foreclosure Scout

> **Purpose:** Turn a 100-name pre-foreclosure list into the 10-20
> deals actually worth your time. Filter fast, score hard, work smart.

---

## TOOLS (all optional)

- **Claude in Chrome** (free, strongly recommended for this skill):
  navigates county recorder, assessor, and probate search forms.
  Most recorder searches are interactive forms, so this is the main
  data engine. County records are current to the day.
- **Firecrawl MCP**: scrapes recorder results when the site returns
  plain HTML, and Redfin pages for value estimates
- **Perplexity MCP**: finds county portal URLs, probate records,
  and obituaries for deceased-owner checks
- **PropStream** (paid list service, supplementary): a second opinion
  on equity or ownership length. County data is more current;
  list services index filings days after recording.
  7-day free trial: trial.propstreampro.com/thrivemode

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). Use each upgrade when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl | WebFetch on the page URL. Redfin and Zillow often block it: try Realtor.com and Homes.com, use search-result snippets, and mark those values **(unverified)**. |
| Claude in Chrome | Many counties also publish foreclosure notices as a monthly PDF or a plain list page (for example Bexar and Dallas County, TX). Search for one first and read it with WebFetch. If the only source is an interactive search form, give the user the exact URL, the document type to pick, and the date range to enter, and ask them to paste the results or export a CSV. Then run Phases 2-4 on what they paste. |

When any fallback was used, end the report with one line naming what Chrome, Perplexity or Firecrawl would have added, and point to the README's "Optional upgrades" section.

> **County first, always.** List services lag by days. For pre-
> foreclosure timing, that gap matters: a trustee sale date can
> be postponed, cancelled, or already sold. Pull directly from the
> county to get what's actually on file today.

> **Before anyone calls these owners:** many states regulate buying
> from homeowners in foreclosure (equity-purchaser and foreclosure-
> rescue laws, for example California Civil Code §1695, with required
> contract language and cancellation rights). Cold calls and texts
> must follow the Do Not Call list and TCPA rules. Include this
> one-line reminder at the end of every report: "Check your state's
> foreclosure-purchase rules with a local real estate attorney and
> scrub numbers against Do Not Call before calling."

---

## WHAT THIS SKILL DOES

- Accepts a county, market area, or raw pre-foreclosure list
- Pulls recent lis pendens (judicial states) or NOD/NTS (non-judicial)
  filings from the county (or works a list you paste in)
- Applies the equity filter first — the single biggest cut
- Stacks 6 additional motivation filters in order of data availability
- Scores surviving leads on a 0–20 scale
- Outputs a ranked list: HIGH / MEDIUM / LOW priority tiers
- Saves the filtered list to deal memory
- Pre-populates HIGH leads into pipeline.md as new leads
- Routes top leads directly to /property-recon

## WHAT THIS SKILL DOES NOT DO

- Does not skip trace (no phone numbers or emails — use paid data)
- Does not run a full property recon on each lead (that is /property-recon)
- Does not guarantee equity figures — uses AVM estimates, not title search
- Does not replace a foreclosure attorney's opinion on timeline/risk

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| County or market area | Yes | "Shelby County TN" or "Dallas TX" |
| Raw list (if you have one) | Optional | Paste addresses, or upload CSV |
| Filing date range | Helpful | "Last 90 days" (default) |
| Equity threshold override | Optional | Default 40%; change to 50% if you want cleaner deals |

---

## FORECLOSURE TYPE BY STATE

Before pulling filings, identify the state's foreclosure process.
This determines WHERE to look and what documents to pull.

```
MOSTLY JUDICIAL (Lis Pendens → Court → Judgment → Sale)
  CT, DE, FL, IL, IN, IA, KS, KY, LA, ME, NJ, NM, NY, ND,
  OH, PA, SC, VT, WI

MOSTLY NON-JUDICIAL (Notice of Default / Notice of Sale → Trustee Sale)
  AK, AL, AZ, CA, CO, DC, GA, ID, MA, MI, MN, MO, MS, MT,
  NC, NH, NV, OR, RI, TN, TX, UT, VA, WA, WV, WY

BOTH ARE COMMON (depends on whether the loan is a mortgage or a deed of trust)
  AR, HI, MD, NE, OK, SD
```

This is a starting guide, not legal advice. Many states allow both
processes, and the paperwork names differ by state (Texas records a
"Notice of Substitute Trustee Sale"; California records a "Notice of
Default"; Colorado's Public Trustee runs its own list). Before
pulling, search "[county] [state] foreclosure notices" and confirm
which document that county actually records.

```
IF judicial → Pull lis pendens (or foreclosure case filings) from the
  county clerk or court
IF non-judicial → Pull the recorded default/sale notices from the
  county clerk or recorder (or the trustee's posted list)
IF user's state unknown → Ask once: "What state is your market in?"
```

---

## FRAMEWORK: The 4-Phase Filter Process

> **Run phases in order.** Each phase eliminates non-deals so you
> spend research time only on leads that have a chance.

---

### Phase 1 — Pull the Raw List

**Source priority:**

```
① County Recorder/Clerk (primary — always current)
  Use Chrome to navigate to the recorder's search portal
  Search: Lis Pendens (judicial) or Notice of Default (non-judicial)
  Date range: Last 90 days (default)
  Extract: Property address, grantor (borrower/owner), grantee (lender),
           filing date, document type, instrument number, loan amount

② User-provided list
  If the user pastes addresses or provides a CSV, use that as the input
  Skip Phase 1 data pull, go directly to Phase 2

③ PropStream (supplementary cross-check only)
  Use ONLY to fill gaps on properties where county data is incomplete
  Do NOT use as the primary list source — it lags recording by days
```

**Chrome workflow for county recorder:**

1. Check `./deals/county-configs/{county}-county-{st}.md` for saved URLs
2. If not cached: search (Perplexity, or WebSearch) for the county's
   foreclosure notices. Queries: "[county] [state] foreclosure notices",
   "[county] [state] recorder lis pendens search online". Prefer a
   monthly PDF or plain list page when one exists: it reads without Chrome.
3. Navigate Chrome to the recorder site (no Chrome: see the fallback table)
4. Search for lis pendens or NOD filings in the last 90 days
5. Extract all results: address, grantor (borrower/owner), grantee (lender),
   filing date, document type, instrument number
6. Screenshot the results table
7. Save the county config to `./deals/county-configs/{county}-county-{st}.md`

**Raw list target:** Aim for 30-150 properties. Over 150 — narrow
your date range or zip code focus first.

---

### Phase 2 — The Equity Filter (Hard Gate)

**This is the first and most important filter.**
No equity = no deal. Run this before any other research.

```
EQUITY REQUIREMENT (default): 40%+

Estimated Equity % = (Estimated Value - Loan Balance) / Estimated Value

IF equity < 40% → REMOVE from list immediately
IF equity 40-49% → Keep, note as THIN MARGIN
IF equity 50-59% → Keep, standard
IF equity 60%+ → Keep, flag as HIGH EQUITY (bonus points in Phase 4)
```

**Equity data sources (use in this priority order):**

```
① Lis Pendens / NOD document (county recorder) → loan amount
   stated in the filing. Many notices show the ORIGINAL loan amount
   (or none at all), not today's balance. Using the original amount
   understates equity, which is the safe direction for a first cut.
   Label it "loan amt (original)" when that's what the filing shows.
   Pair with a Redfin estimate (Firecrawl, or WebFetch) for value.
   Equity % = (estimated value - loan amount) / estimated value
   No loan amount anywhere? Mark equity "unknown", keep the lead,
   and let the other signals score it. Don't invent a balance.

② County assessor assessed value vs. filing loan amount
   Faster to batch — one Chrome session pulls assessed value for
   all addresses. Less precise (assessed value lags market 10-20%)
   but good enough for the first cut. Flag as "~equity (assessed)"

③ Perplexity AVM query → "[address] estimated value [year]"
   Use when Redfin has no listing and assessor value seems off

④ PropStream equity column (supplementary cross-check only)
   Use to validate borderline cases (38-45% equity range)
   where you want a second opinion before cutting a lead
```

**Typical result:** 40%+ equity filter removes ~60-70% of the list.
If fewer than 30% are passing, lower threshold to 35% for this market
or notify the user: "This market has low equity in pre-foreclosures —
consider adjusting your threshold or targeting a different county."

---

### Phase 3 — The Motivation Stack

Run these filters on remaining leads. Each filter narrows the list
further. Run in this order (cheapest/fastest data first):

#### Filter A — Single Person on Title

**Data source:** Owner name from county assessor (already pulled in
Phase 2 — no extra lookup needed)

```
IF owner name contains "and", "&", or two distinct last names →
  LIKELY JOINT OWNERSHIP → keep, no bonus (two people must agree to sell)

IF owner name is a single individual →
  ✓ PASS — single decision-maker, faster closes

IF owner name is an LLC or trust →
  ✗ REMOVE — entity owner, not a distressed homeowner situation
  (Exception: trust with individual trustee + probate signals — keep)
```

#### Filter B — Owned 10+ Years

**Data source:** Last sale date from Redfin/Zillow, PropStream
ownership length, or county recorder deed history

```
IF ownership < 5 years → REMOVE (no time to build equity motive)
IF ownership 5-9 years → Keep but score LOW on this signal
IF ownership 10-19 years → ✓ PASS — accumulated equity + likely life change
IF ownership 20+ years → ✓✓ STRONG PASS — retirement, estate, or hardship situation
```

**How to pull quickly:**
- County recorder deed history (Chrome) — most accurate, same-day
  current. Search by parcel number from the assessor lookup.
  Find the most recent warranty deed or deed of trust transfer date.
- Redfin last sale date (Firecrawl scrape) — fast secondary check
  when county recorder deed search is slow or paginated
- PropStream ownership length — use only to fill gaps, not as primary

#### Filter C — Owner Age 50+

**Data source:** County recorder deed + estimated from purchase year.
Owner age is not publicly available in most county records — estimate
from when they bought the property.

```
ESTIMATION LOGIC (county recorder purchase date):
  Bought 1975-1990 → purchased 35-50 years ago → likely 60-80+ today
  Bought 1990-2005 → purchased 20-35 years ago → likely 45-65+ today
  Bought after 2005 → likely under 50 — score lower on this signal

Flag all age estimates as: "Age: ~[range] (estimated from [year] purchase)"

IF a skip trace service is available and the user wants confirmation:
  Note it as an option — do not block scoring on unconfirmed age
```

#### Filter D — Deceased Owner

**Data source:** Probate filings, Perplexity obituary search

```
DETECTION SIGNALS (check in this order):
① Property listed as "Estate of [Name]" in county recorder records
② Owner name appears in county probate court filings (Chrome)
③ Perplexity obituary search: "[owner name] [city] [state] obituary"
④ PropStream flags "Deceased" — use only to confirm, not as first check

IF deceased confirmed → ✓✓✓ TOP PRIORITY
  Heirs want cash, not management. Pre-foreclosure adds urgency.
  Flag: DECEASED — estate situation. Run /property-recon immediately.
```

**Chrome workflow for probate check:**
1. Check Perplexity for county probate court search portal
2. Search by owner name
3. Look for estate filings, letters testamentary, or probate cases
4. Screenshot and note case number if found

#### Filter E — Probate Filed (Without Confirmed Death)

**Data source:** County probate court (Chrome) — primary.
PropStream probate flag is supplementary only.

```
IF probate case found for owner → ✓✓ HIGH PRIORITY
  Estate going through probate + foreclosure = maximum motivation to sell fast
  Note the case number and filing date

IF no probate found → Not disqualifying — just no bonus score
```

#### Filter F — Vacant Property

**Data source:** County assessor mailing address vs. property address,
PropStream occupancy field

```
PRIMARY METHOD — county assessor mailing address (Chrome):
  Navigate to county assessor → search parcel
  Pull "Mailing Address" or "Owner Address" field
  Compare to property address

IF mailing address ≠ property address → ✓ LIKELY VACANT/ABSENTEE
  Owner not living in the property — lower emotional attachment
  If mailing address is out of state → ✓✓ STRONG SIGNAL

IF mailing address = property address → Owner-occupied
  Not disqualifying in pre-foreclosure (they may still want to sell)
  But score this lower — emotional attachment to the home

NOTE: County assessor mailing address is updated when owners file
homestead exemption changes — more current than PropStream occupancy.
```

---

### Phase 4 — Score and Rank

Score each lead that passed the equity filter. Every signal adds points.

**Only confirmed signals score.** A signal you saw a hint of but could
not confirm (an "estate of" note with no obituary or probate case, an
age guessed from a record you're unsure matches) earns 0 points. List
it under the lead as "○ to verify" so the user knows what to check.

```
SCORING MATRIX

  EQUITY TIER
  ├── 40-49% equity          +0  (passed filter, no bonus)
  ├── 50-59% equity          +2
  └── 60%+ equity            +4

  OWNERSHIP
  ├── Owned 10-19 years      +2
  └── Owned 20+ years        +4

  OWNER PROFILE
  ├── Single on title        +2
  ├── Owner age 50-64        +2
  ├── Owner age 65+          +4
  └── Out-of-state owner     +2

  ESTATE / PROBATE
  ├── Deceased confirmed     +6
  └── Probate filed          +4

  OCCUPANCY
  └── Vacant confirmed       +3

  TIMELINE URGENCY
  ├── Filing < 30 days old   +1  (early — time to work it)
  ├── 30-90 days to sale     +3  (mid-stage — act now)
  └── < 30 days to sale      +5  (URGENT — call today)

  MAX POSSIBLE SCORE: 34 (age and urgency tiers count once each)
```

```
PRIORITY TIERS

  ★ HIGH     Score 12+     Call today
  ◑ MEDIUM   Score 7-11    Call this week
  ○ LOW      Score 1-6     Cold — skip or batch-mail only
```

---

## OUTPUT FORMAT

Follow all rules in `output-format.md` in the start-here skill folder (`../start-here/output-format.md` from this file).

### Header

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  PRE-FORECLOSURE SCOUT
  [County, State] — [Date Range]
  Generated [Month Day, Year]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Summary Block

```
  RAW LIST         87 filings pulled
  Equity filter    24 passed (40%+ equity)
  Stack filters    11 matched 2+ signals
  ─────────────────────────────────────────────

  ★ HIGH PRIORITY    4 leads (call today)
  ◑ MEDIUM           7 leads (call this week)
  ○ LOW PRIORITY    13 leads (mail only)
```

### Lead Table (HIGH and MEDIUM tiers shown in full)

```
  ★ HIGH PRIORITY LEADS

  ① 4827 Elm Creek Dr — [City]
    Equity: 64%    Owned: 22 yrs    Score: 18/34
    ✓ Single on title   ✓ Deceased owner   ✓ Vacant
    ✓ 60%+ equity       ✓ 60 days to sale (URGENT)
    → /property-recon    Full intel pull

  ② 1130 Magnolia Ln — [City]
    Equity: 51%    Owned: 14 yrs    Score: 14/34
    ✓ Single on title   ✓ Owner age 67   ✓ Probate filed
    ✓ Out-of-state owner
    → /property-recon    Full intel pull

  ──────────────────────────────────────────────

  ◑ MEDIUM PRIORITY LEADS

  ③ 309 Birchwood Ave — [City]
    Equity: 47%    Owned: 11 yrs    Score: 9/34
    ✓ Single on title   ✓ Owner 50+   ○ Occupancy unknown
    → Add to call list

  [continue for all medium leads]

  ──────────────────────────────────────────────

  ○ LOW PRIORITY — 13 leads
    Not shown. Saved to file for mail-only follow-up.
```

### Data Sources Block

```
  DATA SOURCES
  ├── County Recorder (Chrome)   ✓ live — filings + loan amounts
  ├── County Assessor (Chrome)   ✓ live — ownership, mailing address
  ├── County Probate (Chrome)    ✓ live — estate filings
  ├── Redfin (Firecrawl)         ✓ live — AVM for equity calc
  ├── Perplexity                 ✓ live — portal URLs, obituaries
  └── PropStream (Chrome)        ○ supplementary — gap fills only
```

List only the sources this run actually used. Mark each one
✓ live, ○ fallback (name the fallback: WebSearch, WebFetch,
pasted by user), or ✗ not available.

---

## DEAL MEMORY — FILES WRITTEN

### New File: Preforeclosure Lists

```
./deals/preforeclosure-lists/
  {county}-county-{st}-{date}.md       ← Full filtered list with scores
  {county}-county-{st}-{date}-raw.md   ← Unfiltered raw list (archive)
```

Format for `{county}-county-{st}-{date}.md`:

```markdown
# Pre-Foreclosure Scout — [County, State]
# Generated: YYYY-MM-DD
# Filing range: [start] to [end]

## Summary
- Raw filings pulled: 87
- Passed equity filter: 24
- High priority: 4
- Medium priority: 7
- Low priority: 13

## HIGH Priority

| # | Address | Equity % | Owned | Score | Signals | Stage |
|---|---------|----------|-------|-------|---------|-------|
| 1 | 4827 Elm Creek Dr | 64% | 22 yrs | 18 | deceased, vacant, 60%+ equity | 60d to sale |
| 2 | 1130 Magnolia Ln | 51% | 14 yrs | 14 | single, age 67, probate, OOS | NOD filed |

## MEDIUM Priority

[table continued]

## LOW Priority

[table continued — for mail campaigns only]
```

### Pipeline Updates

For every HIGH priority lead, append to `./deals/pipeline.md`:

```
| [Address] | [ZIP] | Pre-FC Scout | TBD | New Lead — Pre-FC | [date] | Score [X]/34, [top signals] |
```

### County Config Cache

After navigating recorder/assessor/probate sites, update
`./deals/county-configs/{county}-county-{st}.md` with:
- Recorder filing search URL
- Probate court search URL
- Date range filter fields
- Known quirks

---

## CHAIN INTEGRATION

### Position in the Chain

Pre-Foreclosure Scout generates leads. It sits BEFORE Property Recon.

```
  /preforeclosure-scout          Generate + filter the list
        │
  /property-recon                Full intel on top leads
        │
  /comp-analyzer                 ARV + deal math
        │
  /rehab-estimator               Repair costs (if needed)
        │
  /creative-finance              Structure the deal
        │
  /conversation-coach            Scripts + objection handling
        │
  /deal-stacker                  Prioritize against full pipeline
```

### What Flows Forward to Property Recon

Pass ONLY these fields per lead:

```
Address: [full address]
Pre-FC Score: [X]/34
Signals: [comma-separated confirmed signals]
Equity est: [X]%
Urgency: [days to sale or NOD stage]
Owner: [name if single — for county lookup acceleration]
```

Do NOT pass the full scout report into property-recon. Selective
context only — per the rules in `../start-here/deal-memory.md`.

### After the Report

```
IF HIGH leads exist →
  End with: "You have [N] high-priority leads.
  Run /property-recon on the top one?"
```

---

## ANTI-PATTERNS

1. **Never run recon on all passing leads.**
   Scout narrows to 10-20 leads. Property Recon runs on top 3-5.
   The point is to NOT research everything.

2. **Never skip the equity filter.**
   Even if PropStream shows multiple signals — no equity, no deal.
   This filter is non-negotiable.

3. **Never present the raw list to the user.**
   The user asked for the 10-20 worth their time. Give them that.
   Archive the raw list in deal memory but don't show it.

4. **Never guess equity without flagging uncertainty.**
   If equity is estimated from AVM vs. filing amount, say so:
   "Equity: ~58% (estimated — not title-verified)"

5. **Never ignore urgency.**
   A lead with 12 days to trustee sale and decent equity beats
   a perfect-signal lead with 90 days. Urgency is a scoring
   dimension, not a tiebreaker.

6. **Never mark a lead as LOW without a reason.**
   LOW means "don't call — mail only." Show what it's missing.

7. **Never skip the county config cache.**
   If you navigate a recorder site, save the URL and quirks.
   The next run in this county should not start from scratch.

---

## MCP TOOL LOGIC

```
PRIMARY WORKFLOW (always run this way):
  Phase 1 — County Recorder (Chrome) → pull filings list
  Phase 2 — County Assessor (Chrome) + Redfin (Firecrawl) → equity
  Phase 3 A — County Assessor owner name (already pulled above)
  Phase 3 B — County Recorder deed history (Chrome) → ownership length
  Phase 3 C — Estimate age from purchase year (no extra lookup)
  Phase 3 D/E — County Recorder "Estate of" flag + County Probate (Chrome)
               + Perplexity obituary search for high-score candidates
  Phase 3 F — County Assessor mailing address (already pulled above)
  Expected time: 45-75 min for 100 properties when the county's
  results table shows addresses. Counties that hide the address
  inside each document (Harris and Travis County, TX) run far slower:
  cap the pull at 20-30 filings, narrow by ZIP, or use a paid list.

NO-UPGRADES WORKFLOW (built-in WebSearch + WebFetch only):
  Phase 1 — WebSearch for a published notice list or PDF; WebFetch it.
            None? Give the user the search URL + steps, ask them to paste.
  Phase 2 — WebFetch the appraisal-district page if it's plain HTML;
            otherwise value from Realtor.com/Homes.com or search
            snippets, marked (unverified)
  Phase 3 — Ownership length + mailing address from the same assessor
            page when readable; obituary/probate checks via WebSearch
            on HIGH candidates only
  Mark every field you could not verify. Never fill a gap with a guess.

SUPPLEMENTARY (PropStream, use to fill specific gaps):
  IF a lead's equity is borderline (38-45%) and county + Redfin disagree →
    Cross-check PropStream equity for that specific property
  IF ownership length is not in recorder history →
    Cross-check PropStream length of ownership
  Do NOT run PropStream on the full list — use it surgically

IF county recorder has no online search →
  Notify user:
  "[County] recorder does not have an online lis pendens search.
  Options:
  → Provide a list from a list service or title company
  → Visit the courthouse in person
  → Use PropStream pre-foreclosure filter as a starting list,
    then validate each lead against county assessor for current data
    (7-day free trial: trial.propstreampro.com/thrivemode)"
```

Mention the trial link only here and when the user asks about list
services. Never pressure: the free county pull is the main path.
