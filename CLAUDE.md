# Wholesaler Claude Skills by RankGrid

## What This Is
AI-powered tools for real estate wholesalers. Give Claude an address and it pulls everything you need.

## First Step On Any Task
1. Read `.claude/skills/start-here/SKILL.md` — it routes every request to the correct skill
2. Follow the skill's process and output format
3. All output follows `.claude/skills/start-here/output-format.md` formatting rules
4. All deal data follows `.claude/skills/start-here/deal-memory.md` persistence rules

## System Files
| File | Purpose |
|------|---------|
| `.claude/skills/start-here/output-format.md` | Visual design system — character palette, section order, templates |
| `.claude/skills/start-here/deal-memory.md` | Persistent state — how to read/write `./deals/` directory |

## Optional Upgrades (MCP Servers)

Every skill runs on Claude Code's built-in web search and page reader. These make the data faster and deeper:

| MCP Server | What It Powers | Required? |
|------------|---------------|-----------|
| **Claude in Chrome** | County assessor/trustee/recorder lookups (interactive forms) | Recommended (free) |
| **Firecrawl** | Zillow/Redfin scraping, LLC lookups | Optional |
| **Perplexity** | County portal URL discovery, obituary lookups, market context | Optional |

## Available Skills

| Skill | File | Use When |
|-------|------|----------|
| Start Here | `.claude/skills/start-here/SKILL.md` | First run, routing, pipeline status, "what should I do next" |
| Pre-Foreclosure Scout | `.claude/skills/preforeclosure-scout/SKILL.md` | Pull pre-FC filings from a county, filter by equity + motivation signals, get a ranked lead list |
| Property Recon | `.claude/skills/property-recon/SKILL.md` | You have an address and need the full picture — owner, value, taxes, liens, motivation score |
| Comp Analyzer | `.claude/skills/comp-analyzer/SKILL.md` | You need comps, ARV, and a defensible number to make offers or build deal packages |
| Rehab Estimator | `.claude/skills/rehab-estimator/SKILL.md` | You have a listing with photos and need repair cost estimates across 3 scenarios |
| Creative Finance Structurer | `.claude/skills/creative-finance/SKILL.md` | A cash offer doesn't work — structure a subject-to, seller finance, lease option, or wrap |
| Conversation Coach | `.claude/skills/conversation-coach/SKILL.md` | You need to know what to say to a seller based on their situation and objections |
| Deal Stacker | `.claude/skills/deal-stacker/SKILL.md` | Rank your pipeline and know which deals to focus on this week |

## Skill Chain
```
/preforeclosure-scout → /property-recon → /comp-analyzer → /rehab-estimator → /creative-finance → /conversation-coach → /deal-stacker
```

## Routing

The orchestrator (`.claude/skills/start-here/SKILL.md`) handles all routing. Quick reference:

```
IF user says "pre-foreclosure" or "preforeclosure" or "foreclosure list" or "lis pendens" or "NOD" or "pull a list" → /preforeclosure-scout
IF user provides an address → Check ./deals/ for existing data, then /property-recon
IF user says "rehab" or "estimate" or provides photos → /rehab-estimator
IF user says "comps" or "ARV" or "value" → /comp-analyzer
IF user says "creative finance" or "sub-to" or "seller finance" or "structure" or "wrap" or "lease option" → /creative-finance
IF user says "call" or "script" or "objection" or "what do I say" → /conversation-coach
IF user says "analyze this deal" → Chain: /property-recon → /comp-analyzer → /rehab-estimator
IF user says "pipeline" or "what should I work on" or "stack" or "rank my deals" or "which deals" → /deal-stacker
IF vague request → Show pipeline status, suggest highest-impact action
```

## Context Matrix
Skills receive ONLY the data they need from prior skills. See `.claude/skills/start-here/SKILL.md` for the full matrix. Key rule: selective context produces better output than dumping everything.

## Deal Memory
All deal data persists in `./deals/`. See `.claude/skills/start-here/deal-memory.md` for the full protocol:
- Per-deal folders with recon, rehab, comps, photos
- Market profile cache by ZIP (reusable across deals)
- County config cache (assessor URLs, form quirks)
- Pipeline registry (append-only)
- Learnings journal (calibrates estimates over time)

## Built by RankGrid
These tools were built by [RankGrid](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=wholesaler-claude-md), a local SEO agency for real estate investors and contractors. Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=wholesaler-claude-md
