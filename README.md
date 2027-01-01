# AI Tools for Real Estate Wholesalers

Built by [RankGrid](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=wholesaler-readme), a local SEO agency for real estate investors and contractors.

Give Claude an address. It pulls owner info, tax records, mortgage data, red flags, and a motivation score — all from public records, in under 2 minutes. No paid lookup tools or API keys needed.

---

## What You'll Need

| Requirement | Cost | Why |
|-------------|------|-----|
| [Claude Code](https://claude.com/code) | $20/month (Pro plan) | This is the AI that runs the tools |
| [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude-in-chrome/agkjboahgnlkpcanbedmmbgpnlihkiij) | Free | Recommended. Looks up owners, taxes, and liens on county websites, which only work in a real browser |

Total cost to start: **$20/month**. No API keys needed.

**What you get with just Claude Code:** listing facts, price history, market data, and a rough ARV from built-in web search. Redfin, Zillow, and most county sites block the built-in reader, so owner, tax, and lien data needs the Chrome extension. Without it, Claude gives you the exact county link and what to search, and you look it up yourself.

**Want faster, deeper data?** Two optional API keys plug in with no changes to the tools: Perplexity (~$5 prepaid) for market data and comps, and Firecrawl (free tier) for Redfin and Zillow pages. See [Optional Upgrades](#optional-upgrades) below.

---

## Step 1: Install Claude Code

Claude Code is a command-line tool that lets you talk to Claude inside your terminal. If you've never used a terminal before, don't worry — you just type and press Enter.

### On Mac

1. Press **Cmd + Space** to open Spotlight
2. Type **Terminal** and press **Enter** — a window with a blinking cursor opens
3. Copy this line, paste it in (**Cmd + V**), and press **Enter**:
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
4. Wait for it to finish — you'll see "Claude Code successfully installed!"
5. Type `claude` and press **Enter** to start it
6. It will open your browser to sign in — log in with your Claude account (you need at least a Pro plan at $20/month)
7. Once signed in, go back to your terminal — you're in Claude Code

### On Windows

1. **Install Git first** — download it from [git-scm.com/downloads/win](https://git-scm.com/downloads/win), run the installer, click "Next" on every screen
2. Press **Win + X** and select **Windows PowerShell**
3. Paste this line and press **Enter**:
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
4. Close PowerShell and open it again (so it recognizes the new `claude` command)
5. Type `claude` and press **Enter**
6. Sign in with your Claude account when the browser opens

### Don't have a Claude account yet?

1. Go to [claude.ai/pricing](https://claude.ai/pricing)
2. Sign up for the **Pro plan** ($20/month) — this is the minimum needed for Claude Code
3. You can use Google, Apple, or email to create your account

---

## Step 2: Install the Wholesaler Tools

Make a folder for your deals and start Claude Code inside it. Your deal data gets saved there.

```bash
mkdir -p ~/Documents/my-wholesale-deals
cd ~/Documents/my-wholesale-deals
claude
```

Inside Claude Code, run these two commands, one at a time:

```
/plugin marketplace add miron-tech/wholesaler-claude-skills
/plugin install wholesaler@rankgrid-wholesaler
```

Restart Claude Code (type `/exit`, then `claude` again). Type `/wholesaler` and you'll see all eight tools: `/wholesaler:preforeclosure-scout`, `/wholesaler:property-recon`, `/wholesaler:comp-analyzer`, and the rest. You can also just ask in plain English and Claude picks the right one.

To get new tools and fixes later, run `/plugin marketplace update rankgrid-wholesaler`.

#### Prefer to copy the files yourself?

1. Open your terminal and navigate to wherever you want to keep projects:
   ```bash
   cd ~/Documents
   ```

2. Clone this repo:
   ```bash
   git clone https://github.com/miron-tech/wholesaler-claude-skills.git
   ```

3. Copy the tools into your project folder. You need three pieces: the skills (`.claude`), `CLAUDE.md`, and the `deals` folder (where your deal data is saved):
   ```bash
   mkdir -p ~/Documents/my-wholesale-deals
   cp -r wholesaler-claude-skills/.claude wholesaler-claude-skills/deals wholesaler-claude-skills/CLAUDE.md ~/Documents/my-wholesale-deals/
   ```

   Already have a `CLAUDE.md` in that folder? Don't overwrite it. Paste the contents of ours at the bottom of yours instead.

   The tools install as real Claude Code skills in `.claude/skills/`. Start Claude Code in the folder and type `/` to see them (`/property-recon` and the rest, without the `wholesaler:` prefix), or just ask in plain English and Claude picks the right one.

---

## Step 3: Use It

1. Open Claude Code inside your deals folder. Add `--chrome` if you installed the Chrome extension, so Claude can use it for county lookups:
   ```bash
   cd ~/Documents/my-wholesale-deals
   claude --chrome
   ```

2. Give it an address:
   ```
   Run property recon on 4821 Cedar Ln, Memphis TN 38118
   ```

3. Add any context you have to get better results:
   ```
   Run property recon on 4821 Cedar Ln, Memphis TN 38118. Looks vacant, overgrown yard, mail piling up.
   ```

Use a real address you're working. The ones in this guide only show the format.

Claude pulls the listing facts, comps, market data, and red flags, plus owner, tax, and lien records when Chrome is on. It takes a few minutes. Anything it couldn't reach is marked in the report with the exact link to check, and fields from search snippets are marked **(unverified)**.

---

## Optional Upgrades

Everything above works on its own. These make the data faster and more complete, and the tools use them automatically once they're connected.

| Upgrade | Cost | What it adds |
|---------|------|--------------|
| Perplexity API key | ~$5 to start (prepaid credits) | Faster market data, comps, and neighborhood context |
| Firecrawl API key | Free (1,000 credits a month, no card needed) | Reliable Redfin, Zillow, and county page scraping (those sites often block the built-in reader) |
| Claude in Chrome extension | Free | Recommended (see above). Fills out county assessor and tax forms automatically |

### Upgrade A: Perplexity API Key

Perplexity lets Claude search the internet for property data, neighborhood info, and comparable sales. This is what makes the tool pull live data instead of asking you to look things up.

**Important:** A Perplexity Pro chat subscription ($20/month) is NOT the same thing as API access. You need API credits, which are billed separately.

#### How to get the key

1. Go to [perplexity.ai](https://www.perplexity.ai/) and create an account (Google sign-in is fastest)
2. Once logged in, go to [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api)
   - Or click your **profile icon** (bottom-left) → **Settings** → **API** tab
3. **Add a payment method** — you need to add a credit card before you can create a key
4. **Load prepaid credits** — start with $5, that's enough for dozens of property lookups
   - Perplexity uses prepaid credits (you pay upfront, not after). When credits run out, calls stop working. $5 lasts a long time for this use case.
5. Click **"Generate New Key"**
6. Give it a name (something like "Claude Code" or "Wholesaler Tools")
7. **Copy the key immediately** — it starts with `pplx-` and looks like `pplx-abc123def456...`
   - You will NOT be able to see it again after you close this screen. If you lose it, just generate a new one.

Save this key somewhere — you'll paste it into a config file in Upgrade D.

### Upgrade B: Firecrawl API Key

Firecrawl lets Claude scrape websites like Redfin, Zillow, and county tax records. It reads the data off those pages so Claude can analyze it.

#### Create your account

1. Go to [firecrawl.dev](https://www.firecrawl.dev/) and click **"Start for free"** (or go directly to [firecrawl.dev/signin](https://www.firecrawl.dev/signin))
2. Make sure you're on the **"Sign Up"** tab at the top — not "Log In"
3. Pick how you want to sign up:
   - **Continue with Google** — fastest, one click
   - **Continue with GitHub** — one click if you have a GitHub account
   - **Email + password** — enter your email, create a password, click "Create Account"
4. You might see a CAPTCHA checkbox — just check the box and complete it if it pops up
5. No credit card needed to create an account

#### Get your API key

1. After signing up, you'll land on your **Dashboard** at [firecrawl.dev/app](https://www.firecrawl.dev/app)
2. Your API key is shown right on the main dashboard screen — look for a string that starts with `fc-`
3. If you don't see it, click **"API Keys"** in the left sidebar, or go directly to [firecrawl.dev/app/api-keys](https://www.firecrawl.dev/app/api-keys)
4. Click the **copy icon** next to the key to copy it
5. The key looks like `fc-a1b2c3d4e5f6...` — save it somewhere safe

#### Free credits and adding money

**You get 1,000 free credits every month** — no credit card needed, and they refresh each month. One credit = one page scraped. Each property lookup uses about 5-10 credits (Redfin listing, tax records, etc.), so the free tier covers roughly 100-200 property lookups a month.

Need more? Two ways (prices as of December 2026, check [firecrawl.dev/pricing](https://www.firecrawl.dev/pricing) for current ones):

- **Pay as you go:** add a card and buy credits when you need them. $5 buys 2,500 credits. No monthly fee.
- **Monthly plan:**

   | Plan | Price | Credits/Month |
   |------|-------|---------------|
   | Free | $0 | 1,000 (refreshes monthly) |
   | Hobby | $19/month ($16 if billed yearly) | 15,000 |
   | Standard | $99/month ($83 if billed yearly) | 100,000 |

At 10-20 lookups a week (about 200-800 credits a month), the free tier covers you. If you do run out, pay-as-you-go is cheaper than a plan until you're past about 8,500 credits a month.

Save your API key somewhere — you'll paste it into a config file in Upgrade D.

### Upgrade C: Claude in Chrome (recommended)

County assessor and tax websites use interactive forms — dropdown menus, search buttons, multi-page results. Normal web scrapers can't handle these. The Claude in Chrome extension lets Claude actually use your browser: fill in forms, click buttons, and read the results.

**Without it**, Property Recon still works — Claude will give you the county website URL and tell you what to search manually. **With it**, Claude does the county lookup automatically.

#### How to install

1. Open **Google Chrome** on your computer (this only works in Chrome)
2. Go to the [Chrome Web Store listing](https://chromewebstore.google.com/detail/claude-in-chrome/agkjboahgnlkpcanbedmmbgpnlihkiij)
3. Click **"Add to Chrome"**
4. Click **"Add extension"** in the popup
5. That's it — the extension runs in the background when Claude Code needs it

Then start Claude Code with `claude --chrome` so it can use the extension.

### Upgrade D: Connect Your API Keys

Now you need to tell Claude Code where to find your Perplexity and Firecrawl keys.

#### Option A: Add them once for every project (recommended)

Run these two commands in your terminal (Terminal on Mac, PowerShell on Windows). Replace the keys with yours:

```bash
claude mcp add --scope user perplexity -e PERPLEXITY_API_KEY=pplx-your-key-here -- npx -y @perplexity-ai/mcp-server
claude mcp add --scope user firecrawl -e FIRECRAWL_API_KEY=fc-your-key-here -- npx -y firecrawl-mcp
```

`--scope user` saves them to your user config (`~/.claude.json`), so they're available in every folder. You need [Node.js](https://nodejs.org/) installed for `npx` to work. Restart Claude Code after adding them.

#### Option B: Project-only config

If you only want these tools available in one project folder, create a file called `.mcp.json` in that folder and paste this (replace the two API keys with yours):

```json
{
  "mcpServers": {
    "perplexity": {
      "command": "npx",
      "args": ["-y", "@perplexity-ai/mcp-server"],
      "env": {
        "PERPLEXITY_API_KEY": "pplx-your-key-here"
      }
    },
    "firecrawl": {
      "command": "npx",
      "args": ["-y", "firecrawl-mcp"],
      "env": {
        "FIRECRAWL_API_KEY": "fc-your-key-here"
      }
    }
  }
}
```

Save the file and restart Claude Code from inside that folder. The first time, Claude Code asks you to approve the servers in `.mcp.json`. Say yes.

#### How to verify it's working

1. Start Claude Code (`claude` in your terminal)
2. Type `/mcp` and press Enter. You should see "perplexity" and "firecrawl" listed as connected
3. If you don't see them, run `claude mcp list` in your terminal, double-check your key formatting, and restart Claude Code

---

## Pre-Foreclosure Scout

Name a county and Claude pulls the recent pre-foreclosure filings, cuts every property without real equity, and ranks what's left by how motivated the owner is likely to be. You get a short call list instead of a 100-name spreadsheet.

```
Pull pre-foreclosures for Dallas County TX, last 60 days
```

| Step | What it does |
|------|--------------|
| Pull | Recent lis pendens or trustee-sale notices from the county (the free source, current to the day) |
| Equity gate | Drops anything under 40% estimated equity (you can change the number) |
| Motivation stack | Single on title, owned 10+ years, owner likely 50+, deceased owner, probate filed, absentee or vacant |
| Score | 0-34 points, sorted into call today / call this week / mail only |
| Hand-off | Top leads go to your pipeline and straight into Property Recon |

Already have a list from a list service? Paste it or drop in the CSV and it skips the pull.

**Best with:** Claude in Chrome. Most county recorder searches are interactive forms. Without Chrome, Claude looks for the county's published foreclosure PDF or list page first (Bexar and Dallas County, TX publish one). If the county only has a search form, it gives you the link and exactly what to enter, and you paste the results back.

Equity numbers are estimates from public data, not a title search. Many states regulate buying from owners in foreclosure, and calls must follow Do Not Call rules. Check with a local real estate attorney before you start calling.

---

## What Property Recon Pulls

| Data | Source | Best With |
|------|--------|-------------|
| Owner name, mailing address | County assessor (via Chrome or manual) | Chrome (optional) |
| Assessed value, tax status, delinquency | County assessor + Firecrawl | Firecrawl |
| Listing data, price history, photos | Redfin/Zillow scrape | Firecrawl |
| Comparable sales | Perplexity search + Redfin | Perplexity + Firecrawl |
| Mortgage balance, equity estimate | Perplexity + county records | Perplexity |
| Liens, code violations | County records | Chrome (optional) |
| Neighborhood data (median values, DOM, crime) | Perplexity | Perplexity |
| Motivation score (0-25) | Calculated from all signals above | — |

No upgrades connected? Claude uses built-in web search for all of it. For county records behind an interactive form, it gives you the exact link and what to search, and still calculates the motivation score.

---

## Rehab Estimator

Give Claude property photos and it produces a line-item rehab estimate. Photos can come from anywhere:

- **A listing** — give Claude a Redfin or Zillow URL (or just the address, it'll find it) and it browses the photos via Chrome
- **Your own photos** — took photos on a walkthrough or drive-by? Drop them in a folder and give Claude the path
- **Google Drive** — seller or agent sent you photos? Download them to a folder and point Claude at it

**What it produces:**

- **R.E.H.A.B.+F Score** — 6-zone condition grading (Roof/Exterior, Electrical/HVAC, Hydro/Plumbing, All Interior Surfaces, Bathrooms/Kitchen, Foundation/Structure)
- **Line-item repair budget** — every item with cost ranges, not single numbers
- **Three scenarios** — rental-ready (minimum viable), mid-range flip, and full worst-case
- **Hidden cost risks** — flags items photos can't confirm (asbestos, galvanized pipes, foundation movement) based on year built
- **Deal impact** — plugs repair numbers into the 70% rule to calculate your max offer

**Examples:**
```
Run a rehab estimate on 9631 Silver Meadow Dr, Dallas TX 75217. Listed on Redfin as investor special.
```
```
Run a rehab estimate using the photos in ~/Desktop/cedar-ln-photos/
```
```
I have property photos in ~/Downloads/seller-photos/. Run a rehab estimate for 4821 Cedar Ln, Memphis TN. 3/2, 1,400 sqft, built 1972, slab foundation.
```

Works best after Property Recon — it uses the property details (year built, foundation type, HVAC type) to make smarter estimates.

**Best with:** Depends on your photo source. Local folder photos need nothing extra, because Claude reads images directly. Listing photos need the Chrome extension so Claude can see the gallery. Without it, save the listing photos to a folder and point Claude at that. Local contractor costs come from built-in web search, or from Perplexity if it's connected.

### What Rehab Estimator Analyzes

| Zone | What It Covers | Best With |
|------|---------------|-------------|
| Roof, Exterior & Envelope | Roof, siding, windows, doors, yard, fence | Chrome |
| Electrical & HVAC | Panel, wiring, heating, cooling, fixtures | Chrome |
| Plumbing | Water damage, mold, water heater, fixtures, pipes | Chrome |
| Interior Surfaces | Walls, ceilings, flooring, trim, doors, paint | Chrome |
| Bathrooms & Kitchen | Cabinets, counters, appliances, fixtures, tile | Chrome |
| Foundation & Structure | Foundation type, settling, subfloor, termites | Chrome |

Cost tables are calibrated for DFW with adjustment factors for Memphis, Houston, San Antonio, Phoenix, Atlanta, and other major investor markets.

---

## Comp Analyzer

Give Claude a property address and it finds comparable sales, calculates ARV, and tells you your max offer — no manual comp research needed.

**What it does:**

1. **Wide search** — uses Perplexity to find recent sales near the subject property (adjustable radius and time window)
2. **Deep scrape** — uses Firecrawl to pull detailed data from Redfin, Zillow, and county records for each comp
3. **Filter & adjust** — keeps only qualified comps (±20% sqft, ±1 bed/bath, within 1 mile, last 90 days) and applies adjustments for differences in size, features, and condition
4. **Calculate ARV** — averages adjusted $/sqft across remaining comps, cross-references with Zillow/Redfin automated estimates, assigns a confidence level
5. **Deal math** — runs the 70% rule with your repair estimate to give you a max allowable offer range

**Examples:**
```
Run comps for 4821 Cedar Ln, Memphis TN 38118. 3/2, 1,450 sqft, built 1960. Needs full rehab, estimated repairs $50K.
```
```
What's the ARV on 512 Walnut Rd, Dallas TX? It's a 4/3, 2,200 sqft. Renovated condition.
```
```
Pull comps for this deal — I need to build a package for my buyers.
```

Works best after Property Recon — it uses the property details (beds, baths, sqft, condition) to find better comps. But you can run it standalone with any address.

### What Comp Analyzer Pulls

| Data | Source | Best With |
|------|--------|-------------|
| Recent comparable sales (addresses, prices, details) | Perplexity search | Perplexity |
| Detailed comp data (sqft, beds, baths, sale date, DOM, condition) | Redfin/Zillow scrape | Firecrawl |
| Assessed values, last recorded sale | County assessor | Firecrawl or Chrome |
| Automated value estimates (Zestimate, Redfin Estimate) | Perplexity search | Perplexity |
| Area median price, average $/sqft, market trends | Perplexity search | Perplexity |

**Confidence levels:** The report tells you how reliable the ARV estimate is — HIGH (4+ tight comps), MODERATE (3-4 comps with some variance), LOW (1-2 comps or wide search area), VERY LOW (no good comps, zip code averages only). You always know how much to trust the number.

---

## Seller Conversation Coach

Paste any seller conversation — text threads, emails, call notes — and get the exact next message to send.

**What it does:**

1. **Reads the conversation** — identifies seller motivation level, emotional state, and objections
2. **Detects creative finance opportunities** — catches when a seller mentions their mortgage, low rate, or payments
3. **Recommends your next message** — the actual words to send, not a generic template
4. **Explains why it works** — so you learn to read sellers, not just copy-paste
5. **Predicts their response** — tells you what they'll likely say back and how to handle each scenario

**Examples:**
```
Here's my text thread with a seller on Sample Rd. He hasn't responded in 5 days. What should I say?
```
```
This seller keeps saying her neighbor sold for $175K. How do I handle this objection?
```
```
Probate lead — daughter inherited the house, sounds overwhelmed. What's the right approach?
```

Works best after Property Recon — it uses your intel (tax status, ownership length, Redfin estimate) to calibrate the coaching. But you can run it standalone with just the conversation.

**Best with:** Nothing extra. This skill runs standalone and gets sharper when Property Recon and Comp Analyzer data is available.

---

## Help Us Map More Cities

Property Recon can auto-check code violations in cities that publish open data (Dallas, New Orleans, LA, San Francisco, Buffalo, Mesa AZ, Seattle — so far). For other cities, it falls back to a phone number.

**If you find a city with an open data portal for code violations** — [open an issue](https://github.com/miron-tech/wholesaler-claude-skills/issues/new?template=new-city-data-source.yml). There's a template that takes 30 seconds to fill out. We'll add it to the lookup table so it works automatically for everyone.

---

## Creative Finance Structurer

When a cash offer doesn't work, structure a creative deal instead. Give Claude the property details, the seller's situation, and the existing mortgage info — it runs the numbers on every structure and tells you which one to use.

**What it does:**

1. **Analyzes the deal for creative finance viability** — subject-to, seller financing, lease option, wrap mortgage, and hybrids
2. **Calculates the full math** — monthly payments, cash flow, equity position, cash-on-cash ROI, and exit scenarios
3. **Compares creative vs. cash offer** — shows both options side by side so you can see the real difference
4. **Writes your seller pitch** — the exact words to say to present the creative offer
5. **Discloses the risks** — due-on-sale clause, legal complexity, what to watch for

**Examples:**
```
Structure a deal for 742 Maple Ave, San Antonio TX 78201. Owner owes $95K at 3.25%, 24 years left. Property worth $165K as-is. Relocating in 30 days.
```
```
Cash offer doesn't pencil on this one — what creative structures make sense for 4821 Cedar Ln, Memphis TN?
```
```
Seller is free and clear on a house worth $180K. She wants income, not a lump sum. What do I offer her?
```

Works best after Property Recon and Comp Analyzer — uses the mortgage data, ARV, and repair totals from those reports. But you can run it standalone with the details you have.

**Best with:** Nothing extra. It pulls current mortgage and rental rates with built-in web search, so the math runs on real numbers. Perplexity makes those lookups faster.

### What Creative Finance Structurer Analyzes

| Structure | When It Works | Key Numbers |
|-----------|--------------|-------------|
| Subject-To | Seller has a low-rate mortgage they'd lose by listing | Monthly PITI, equity captured, cash-on-cash ROI |
| Seller Financing | Property is free and clear, seller wants income | Down payment, monthly payment, seller's total return |
| Lease Option | Seller wants their price but can wait, good condition | Monthly spread, option fee, profit at exercise |
| Wrap Mortgage | You hold sub-to and want to sell with financing | Underlying vs. wrap payment, monthly spread |
| Hybrid | None of the above fits perfectly | Combination of any two structures |

Every analysis includes a cash offer comparison so you always know the difference between creative and traditional.

---

## Deal Stacker

Stop chasing 20 leads equally. Stack-rank your pipeline so you spend this week on the 3 deals most likely to close and pay you.

**What it does:**

1. **Scores every deal across 5 dimensions** — Spread (profit potential), Temperature (seller motivation), Ability (deal certainty), Clock (speed to close), Kick (effort required) — 0-25 points total
2. **Classifies each deal by exit strategy** — cash assignment, sub-to, seller finance, lease option, or JV — before ranking
3. **Identifies your top 3 deals to focus on this week** — with the ONE next action per deal, not vague advice
4. **Verifies ARV when spread is thin** — uses Perplexity and Firecrawl to cross-check numbers before you prioritize on bad data
5. **Flags what's dying** — stale leads, expiring contracts, deals with no buyer and 10 days left
6. **Builds a day-by-day schedule starting from today** — not a generic template

**Examples:**
```
Here's my pipeline — 8 leads, 2 under contract. Which ones should I focus on this week?
```
```
I have 3 deals in negotiation. Which one is closest to closing?
```
```
Stack rank my pipeline. I have 20 hours this week and need to close 1 deal this month.
```

Works best after you've run Property Recon and Comp Analyzer on your deals — it uses that data automatically. But you can run it with just the basics (address, status, asking price, ARV guess) and it'll still tell you where to focus.

**Best with:** Nothing extra. It verifies ARVs and rental rates with built-in web search. Perplexity speeds that up, and Firecrawl adds deeper comp checks on thin-spread deals.

### What Deal Stacker Produces

| Output | What It Includes |
|--------|-----------------|
| Ranked pipeline table | All deals with STACK scores, exit strategy, and priority tier |
| Top 3 deep dive | Numbers, exit strategy recommendation, ARV status, ONE next action |
| Other deals | Brief status + action for non-priority deals |
| Pipeline health flags | Expiring contracts, stale leads, thin spreads, empty pipeline warnings |
| Weekly schedule | Day-by-day action plan built around your available hours, starting from today |

---

## Want It Connected to a CRM?

Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=wholesaler-readme

---

## Troubleshooting

**"command not found: claude"**
Close your terminal and open a new one. If it still doesn't work, the install may not have added Claude to your PATH. Run:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

**`/plugin` command not found or the install fails**
Update Claude Code first: run `claude update` in your terminal, then try the two `/plugin` commands again. Still stuck? Use the "Prefer to copy the files yourself?" steps in Step 2.

**The tools don't show up after installing**
Restart Claude Code (type `/exit`, then `claude`). Run `/plugin` to check that `wholesaler` is installed and enabled.

**Perplexity or Firecrawl not connecting**
- Make sure you fully quit and restarted Claude Code after adding your keys
- If you used a `.mcp.json` file, make sure the JSON is valid (no trailing commas, matching brackets)
- Check that your Perplexity account has credits loaded

**"No MCP servers found"**
Run `claude mcp list` in your terminal to see what's configured. If nothing shows up, add the servers again with the `claude mcp add --scope user ...` commands from Upgrade D. If you used a project `.mcp.json`, make sure it sits in the folder you start `claude` from and that you approved it when Claude Code asked.

**Chrome extension not working**
Make sure you're using Google Chrome (not Safari, Firefox, or Edge). The extension needs to be installed and enabled in Chrome's extension settings.

**Firecrawl ran out of credits**
The free tier gives you 1,000 credits a month, and they refresh each month. Need more before then? Add a card and buy credits as you go ($5 for 2,500), or pick a plan at [firecrawl.dev/pricing](https://www.firecrawl.dev/pricing).

---

## Who This Is For

- Solo wholesalers who want Claude as a second brain for deal analysis
- Virtual wholesalers who need fast property research in unfamiliar markets
- Anyone who's tired of spending 20-45 minutes per property on manual lookups

## Who This Is NOT For

- Agents doing retail listings (these are built for off-market acquisitions)
- Anyone expecting a fully automated deal machine (you still close deals — Claude does the research)
- People who aren't willing to install Claude Code (it takes about 5 minutes)

---

## License

MIT. See [LICENSE](LICENSE). Use these however you want. If they help you close a deal, that's all we need.

---

Built by Miron Briley at [RankGrid](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=wholesaler-readme). RankGrid builds lead websites that rank and gets real estate investors and contractors found on Google and AI search. Want to see where your site stands? Get a [free SEO audit](https://audit.rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=wholesaler-readme).
