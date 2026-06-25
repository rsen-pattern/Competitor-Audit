# Data Collection Guide

Step-by-step instructions for exporting all data needed for the SEO competitor audit. Set the country filter to your target market before every export.

---

## SEMRush Exports -- For Your Site AND Each Competitor (3-5 Competitors)

### 1. Domain Overview
- **Path:** Domain Overview > Enter domain > Export
- **Data captured:** Authority Score, organic traffic, organic traffic value, paid traffic, total organic keywords, total backlinks, referring domains
- **Filename:** `{domain}_domain-overview.csv`

### 2. Organic Research -- Positions (All Keywords)
- **Path:** Organic Research > Positions > Export All
- **Data captured:** Every ranking keyword with position, search volume, URL, traffic %, keyword difficulty (KD), CPC, SERP features present, intent type (I/C/T/N)
- **Filename:** `{domain}_organic-positions.csv`
- **Tip:** If over 100k rows, filter to Top 50 positions

### 3. Organic Research -- Pages (Top Pages)
- **Path:** Organic Research > Pages > Export
- **Data captured:** Top pages ranked by estimated traffic, keyword count per page, traffic value per page
- **Filename:** `{domain}_top-pages.csv`

### 4. Organic Research -- Subfolders
- **Path:** Organic Research > Subfolders > Export
- **Data captured:** Traffic distribution across site sections (blog, services, products, templates, tools, etc.)
- **Filename:** `{domain}_subfolders.csv`
- **Why:** Reveals which parts of a competitor's site architecture drive the most value

### 5. Backlink Analytics -- Overview
- **Path:** Backlink Analytics > Enter domain > Overview > Export
- **Data captured:** Total backlinks, referring domains, authority distribution, follow/nofollow ratio, anchor text distribution, referring domain types, new/lost domains over time
- **Filename:** `{domain}_backlinks-overview.csv`

---

## SEMRush Exports -- Comparative Reports (Run Once With All Domains)

### 6. Keyword Gap
- **Path:** Keyword Gap > Enter your domain + up to 4 competitors
- **Export three filtered views:**
  - All keywords > `keyword-gap_all.csv`
  - Missing (competitors rank, you don't) > `keyword-gap_missing.csv`
  - Weak (you rank lower than competitors) > `keyword-gap_weak.csv`
- **Tip:** Filter to Top 20 or Top 50 positions for manageable file sizes. Try filtering by intent type (Commercial + Transactional first, then Informational separately)

### 7. Backlink Gap
- **Path:** Backlink Gap > Enter your domain + competitors
- **Data captured:** Referring domains linking to competitors but not you, with authority scores and link counts
- **Filename:** `backlink-gap.csv`

---

## SEMRush Exports -- For Your Site Only

### 8. Organic Research -- Competitors
- **Path:** Organic Research > Competitors > Export
- **Data captured:** List of SEMRush-identified competitor domains with common keywords count, competition level, SE keywords total
- **Filename:** `yoursite_organic-competitors.csv`
- **Why:** Validates your competitor selection and may reveal SERP competitors you hadn't considered

### 9. Site Audit -- Issues
- **Path:** Site Audit > Run audit > Export all issues
- **Data captured:** Health score, errors, warnings, notices organized by category
- **Filename:** `yoursite_site-audit.csv`

### 10. Position Tracking (If Configured)
- **Path:** Position Tracking > Export
- **Data captured:** Daily ranking data for tracked keywords, competitor positions, SERP feature ownership, visibility trends
- **Filename:** `yoursite_position-tracking.csv`

---

## SEMRush Exports -- Competitor-Only

### 11. Advertising Research -- Positions (Each Competitor)
- **Path:** Advertising Research > Positions > Export
- **Data captured:** Keywords competitors are bidding on in Google Ads, ad copy, CPC, estimated traffic
- **Filename:** `{domain}_paid-keywords.csv`
- **Why:** If competitors are paying for a keyword, it is likely profitable. These are high-converting terms worth targeting organically.

---

## Additional Data Sources

### Google Search Console (Your Site -- Strongly Recommended)
- **Path:** Performance > Search Results > Export (last 12-16 months)
- **Data:** Actual queries, pages, clicks, impressions, CTR, average position
- **Filename:** `gsc-performance.csv`
- **Why:** SEMRush estimates traffic; GSC gives you real click data

### Google Analytics 4 (Your Site -- Strongly Recommended)
- **Path:** Reports > Engagement > Landing Pages > Filter to organic > Export
- **Data:** Sessions, engaged sessions, engagement rate, conversions, revenue by organic landing page
- **Filename:** `ga4-landing-pages.csv`
- **Why:** Ties SEO performance to actual business outcomes

### Core Web Vitals (All Domains -- Recommended)
- Run each domain's homepage + top 3-5 landing pages through Google PageSpeed Insights
- Record in a CSV using the template in `templates/core-web-vitals.csv`
- **Filename:** `core-web-vitals.csv`

### Manual Competitive Review (All Domains -- Recommended)
- Visit each site and fill in the template in `templates/manual-review.csv`
- **Filename:** `manual-review.csv`

### Website Engagement Metrics (All Domains -- Optional)
- Use SimilarWeb (free tier) or SEMRush Traffic Analytics
- Fill in the template in `templates/engagement-metrics.csv`
- **Filename:** `engagement-metrics.csv`
