# Quick-Start Checklist

Complete these steps before running the audit prompt in Claude Code.

## Data Collection

- [ ] Export Tier 1 data for all domains:
  - [ ] Domain Overview (all domains)
  - [ ] Keyword Gap (missing + weak + all)
  - [ ] Top Pages (all domains)
  - [ ] Backlink Gap
  - [ ] Organic Positions (all domains)
- [ ] Export Tier 2 data if available:
  - [ ] Subfolders (all domains)
  - [ ] Backlinks Overview (all domains)
  - [ ] Google Search Console performance (your site)
  - [ ] GA4 landing pages (your site)
  - [ ] Site Audit (your site)
- [ ] Export Tier 3 data if available:
  - [ ] Core Web Vitals (all domains)
  - [ ] Manual Review (all domains)
  - [ ] Paid Keywords (competitors)
  - [ ] Engagement Metrics (all domains)
  - [ ] Organic Competitors (your site)
  - [ ] Position Tracking (your site)

## Data Quality

- [ ] All exports use the same country/region filter
- [ ] All exports are from the same date range (within 1 week)
- [ ] Files follow the naming convention in the README
- [ ] All CSV files placed in `data/exports/`

## Prompt Preparation

- [ ] Open `prompts/master-audit-prompt.md`
- [ ] Replace `[My Website]` with your domain
- [ ] Replace `[Industry/Niche]` with your industry
- [ ] Replace `[Primary Products/Services]` with your offerings
- [ ] Replace `[Target Audience]` with your audience description
- [ ] Replace `[Geographic Focus]` with your target market
- [ ] Replace `[Current SEO Maturity]` with your current status
- [ ] Replace `[Business Goals]` with specific, measurable goals
- [ ] Replace `[Budget/Resource Context]` with your team capacity
- [ ] Replace `[Competitors]` with confirmed competitor domains
- [ ] Replace `[Date of Data Export]` with the export date
- [ ] List every uploaded file in the DATA FILES section

## Run the Audit

- [ ] Paste the completed prompt into Claude Code with all data files
- [ ] Review the generated report for accuracy
- [ ] Save the report for baseline comparison in future re-audits
