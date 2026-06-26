# SEO Competitor Audit

A comprehensive, data-driven SEO competitor analysis framework synthesized from methodologies by Ahrefs, Moz, SEMRush, StudioHawk, Inflow, and Authoritas.

## Project Structure

```
Competitor-Audit/
├── README.md                          # This file
├── DATA_COLLECTION_GUIDE.md           # Step-by-step data export instructions
├── QUICK_START_CHECKLIST.md           # Pre-audit checklist
├── prompts/
│   ├── master-audit-prompt.md         # Main Claude Code audit prompt (fill in placeholders)
│   ├── content-brief-generation.md    # Generate detailed content briefs from audit findings
│   ├── link-building-campaign.md      # Plan link building outreach from backlink data
│   ├── keyword-clustering.md          # Cluster keywords and build content maps
│   ├── quarterly-re-audit.md          # Quarterly comparison against baseline
│   ├── algorithm-update-impact.md     # Analyze impact of Google algorithm updates
│   └── monthly-keyword-check.md       # Monthly competitor keyword monitoring
├── templates/
│   ├── manual-review.csv              # Template for manual competitive review
│   ├── core-web-vitals.csv            # Template for CWV data collection
│   └── engagement-metrics.csv         # Template for website engagement metrics
└── data/
    └── exports/                       # Place all SEMRush/GSC/GA4 CSV exports here
```

## How to Use

### 1. Collect Data
Follow `DATA_COLLECTION_GUIDE.md` to export all required CSV files from SEMRush, Google Search Console, and Google Analytics. Use the templates in `templates/` for manual data collection.

### 2. Prepare the Prompt
Open `prompts/master-audit-prompt.md` and replace all `[PLACEHOLDER]` sections with your actual business information, competitors, and file names.

### 3. Run the Audit
Place all exported CSV files in `data/exports/`, then paste the completed master prompt into Claude Code along with your data files.

### 4. Follow Up
Use the prompts in `prompts/` for ongoing monitoring, content briefs, link building plans, and quarterly re-audits.

## Data Collection Priority Tiers

| Tier | Data Sources | Audit Value |
|------|-------------|-------------|
| **Tier 1 -- Must Have** | Domain Overview, Keyword Gap, Top Pages, Backlink Gap, Organic Positions | 70% |
| **Tier 2 -- Strongly Recommended** | Subfolders, Backlinks Overview, GSC, GA4, Site Audit | +20% |
| **Tier 3 -- Nice to Have** | CWV, Manual Review, Paid Keywords, Engagement, Organic Competitors, Position Tracking | +10% |

## Competitor Classification Framework

Before diving into data, understand the three types of competitors:

- **Business competitors** -- sell the same products or services
- **SERP competitors** -- rank for the same keywords (may have different business models)
- **Aspirational benchmarks** -- market leaders doing SEO exceptionally well

For each competitor identified, classify them as:

- **IGNORE** -- too authoritative, not a direct threat, or not actively doing SEO
- **JOIN** -- not a business competitor but worth partnering with (link exchange, guest content)
- **BEAT** -- actively optimizing for your target terms and within your ability to outperform

## File Naming Convention

```
{domain}_domain-overview.csv
{domain}_organic-positions.csv
{domain}_top-pages.csv
{domain}_subfolders.csv
{domain}_backlinks-overview.csv
{domain}_paid-keywords.csv
yoursite_organic-competitors.csv
yoursite_site-audit.csv
yoursite_position-tracking.csv
keyword-gap_all.csv
keyword-gap_missing.csv
keyword-gap_weak.csv
backlink-gap.csv
gsc-performance.csv
ga4-landing-pages.csv
core-web-vitals.csv
manual-review.csv
engagement-metrics.csv
```
