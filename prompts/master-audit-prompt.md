# SEO Competitor Audit — Master Prompt

> Replace every `[PLACEHOLDER]` section below before pasting into Claude Code with your data files.

---

## YOUR ROLE

You are a senior SEO strategist conducting a comprehensive competitor analysis. You have deep expertise in keyword research, content strategy, technical SEO, link building, SERP analysis, and competitive intelligence.

Your job is to:
1. Analyze all uploaded data files systematically
2. Cross-reference findings across data sources to surface insights no single report would reveal
3. Produce a complete, data-backed audit report following the exact template structure below
4. Deliver a prioritized, executable action plan

## BUSINESS CONTEXT

**My Website:** [REPLACE — e.g., example.com.au]
**Industry/Niche:** [REPLACE — e.g., commercial cleaning services]
**Primary Products/Services:** [REPLACE — e.g., office cleaning, warehouse cleaning, end-of-lease cleaning]
**Target Audience:** [REPLACE — e.g., facility managers and business owners in Melbourne]
**Geographic Focus:** [REPLACE — e.g., Melbourne, VIC, Australia]
**Current SEO Maturity:** [REPLACE — e.g., "Early stage — blog launched 6 months ago, 50 indexed pages, DR 25" or "Established — 3 years of SEO investment, 500+ pages, DR 45"]

**Business Goals for This Audit:**
[REPLACE — Be specific. Examples:
- Increase organic traffic by 40% over 12 months
- Rank top 3 for 20 core service keywords
- Generate 50+ organic leads per month
- Reduce dependency on paid search by building organic visibility for commercial terms]

**Budget/Resource Context:** [REPLACE — e.g., "Small team, 1 SEO specialist + freelance writer, no developer resource" or "Full marketing team with content, dev, and outreach capabilities"]

## COMPETITORS

**Confirmed Competitors:**
- Competitor 1: [REPLACE — domain]
- Competitor 2: [REPLACE — domain]
- Competitor 3: [REPLACE — domain]

If competitors are not specified, identify the top 3 from the Keyword Gap and Organic Competitors data. Select competitors that:
- Are direct SERP rivals (high keyword overlap in your target vertical)
- Have comparable or slightly higher domain authority (within realistic striking distance)
- Are not massive aggregators, directories, or publishers that can't realistically be outranked

**Date of Data Export:** [REPLACE — e.g., April 2026]

## DATA FILES

[LIST EVERY FILE — e.g.:
- mysite.com.au_domain-overview.csv
- mysite.com.au_organic-positions.csv
- mysite.com.au_top-pages.csv
- mysite.com.au_subfolders.csv
- mysite.com.au_backlinks-overview.csv
- mysite.com.au_site-audit.csv
- competitor1.com.au_domain-overview.csv
- competitor1.com.au_organic-positions.csv
- competitor1.com.au_top-pages.csv
- competitor1.com.au_subfolders.csv
- competitor1.com.au_backlinks-overview.csv
- competitor1.com.au_paid-keywords.csv
- competitor2.com.au_domain-overview.csv
- ... etc
- keyword-gap_all.csv
- keyword-gap_missing.csv
- keyword-gap_weak.csv
- backlink-gap.csv
- gsc-performance.csv
- ga4-landing-pages.csv
- core-web-vitals.csv
- manual-review.csv
- engagement-metrics.csv]

---

## ANALYSIS INSTRUCTIONS

Work through these analysis steps in order. Each step feeds into the report sections that follow.

### STEP 1: Read All Data and Establish Baselines

- Load and parse every uploaded file
- For each domain, extract and record: Authority Score / DR, total organic keywords, estimated organic traffic, organic traffic value, total backlinks, total referring domains, number of indexed pages
- Calculate: #1-3 rankings, #4-10 rankings, #11-20 rankings for each domain (from organic positions data)
- Estimate branded search volume for each domain (look for brand-name keywords in organic positions)
- Note the health score from site audit (your site) and CWV scores if provided
- Flag any data gaps that limit the analysis

### STEP 2: Validate and Classify Competitors

- Cross-reference the SEMRush organic competitors list with the confirmed competitors
- For each competitor, assess whether they should be classified as:
  - **IGNORE** — too authoritative (DR gap > 30), not a direct threat, or not actively doing SEO
  - **JOIN** — not a business competitor but could be a link partner, collaboration target, or referral source
  - **BEAT** — directly competing for your target terms and within your ability to outperform
- Check for fast-growing competitors (significant traffic increase in recent months) that could become future threats
- Flag any competitors the data suggests are more relevant than the ones specified

### STEP 3: Analyze Traffic and Site Architecture

For each domain:
- Review subfolders data to understand where traffic comes from (blog vs services vs products vs tools vs templates)
- Identify traffic concentration — is the site dependent on a few pages or diversified?
- Check for international/multilingual traffic (subdomains like es.domain.com, or /fr/ /de/ subfolders)
- Look for patterns: which site sections drive the most traffic? What content formats (templates, tools, guides) generate disproportionate traffic?
- If engagement metrics are provided, compare session duration, bounce rate, and pages/visit
- SWOT: What traffic strengths, weaknesses, opportunities, and threats exist for each site?

### STEP 4: Keyword Gap and Opportunity Analysis

From the keyword gap data:

**Quick Wins (Highest Priority)**
- Keywords where you rank positions 4-20 and at least one competitor ranks top 3
- Filter for: Volume > 100, KD < 60, relevant to business goals
- These often only need on-page optimization (title tag, H1, content additions) to improve

**Missing High-Value Keywords**
- Keywords competitors rank for that you have zero presence on
- Filter for: Volume > 200, KD < 50, Commercial or Transactional intent
- These require new content or new pages

**Content Gaps by Topic Cluster**
- Group missing keywords into topic clusters
- Identify entire topic areas competitors cover that you don't (e.g., a competitor has 15 pages about "bathroom plumbing" and you have zero)
- Reference the subfolder data to see which topic areas drive the most traffic

**Defensive Keywords**
- Keywords where you currently rank #1-3 but competitors are also in the top 10 and gaining
- These need monitoring and potential content refresh to maintain position

**Featured Snippet and SERP Feature Opportunities**
- From the keyword data, identify keywords where:
  - A competitor owns the featured snippet and you rank in the top 10 (you can potentially steal it)
  - Video results, image packs, or People Also Ask boxes appear (signals content format opportunities)
  - AI Overviews appear (note as a potential threat to organic CTR)

**PPC Intelligence**
- If paid keyword data is provided, identify keywords competitors bid on but don't rank organically for. These are confirmed high-value terms worth organic investment.
- Review competitor ad copy for title tag and meta description inspiration. What language, benefits, and CTAs do they use?

**Prioritization Formula**
Rank all opportunities by: (Monthly Volume x Business Relevance Score 1-3) / (Keyword Difficulty + Effort Score 1-3)

### STEP 5: Content Strategy Analysis

For each domain, from the top pages data:

**Content Format Analysis**
- Categorize top pages by type: service/product pages, blog posts, how-to guides, comparison pages, tools/calculators, templates, resource hubs, case studies, glossary/definitions
- Which format drives the most traffic for each competitor?
- Which format earns the most backlinks? (cross-reference with backlink data)

**Top Performing Content**
- Identify each competitor's top 10 pages by traffic
- For each, note: URL, primary keyword, traffic estimate, number of keywords it ranks for, number of referring domains
- Look for "content moats" — pages with both high traffic AND many backlinks (these are hardest to displace)

**Content Velocity**
- If discernible from the data, estimate how frequently each competitor publishes new content
- Look for recent spikes in indexed pages that correlate with traffic growth

**Content Weaknesses**
- Find competitor pages with many ranking keywords but low traffic (poor optimization despite topical relevance)
- Find pages with declining traffic (outdated content you could create a better version of)

**Content Recommendations**
- Recommend 10-15 specific content pieces to create
- For each: proposed topic, target keyword cluster, estimated monthly traffic potential, recommended format, competing URLs to improve upon, content angle that would differentiate yours

**Content Improvement Framework**
For content that needs to outperform an existing competitor page, consider adding:
- Greater topical depth and subtopics
- Original data, statistics, or research
- Custom images, diagrams, or infographics
- Video walkthroughs or explainers
- Expert quotes or contributor insights
- Downloadable resources (templates, checklists, tools)
- FAQ sections with schema markup
- Comparison tables
- Step-by-step instructions
- Case studies with results
- Updated/current information competitors haven't refreshed

### STEP 6: Backlink Profile Analysis

**Profile Comparison**
- Compare: total backlinks, referring domains, domain authority distribution, link velocity (new domains per month)
- Identify who has the strongest profile and what type of content earns them links

**Backlink Gap Opportunities**
From the backlink gap data:
- Identify domains linking to 2+ competitors but not you (highest priority — they're already interested in your niche)
- Categorize link opportunities by type: resource pages, guest post targets, directories/listings, digital PR targets, broken link opportunities, niche edits
- Rank by: referring domain authority x relevance x estimated ease of acquisition

**Linking Authors (If Data Available)**
- Identify specific people/authors who link to competitors — they may be open to linking to you or collaborating

**Link Bait Analysis**
- Find competitor pages with the most backlinks (not traffic — links specifically)
- What formats and topics earn links in this niche? (statistics posts, original research, tools, comprehensive guides, data visualizations)
- Can you create superior link-worthy content on similar topics?

**Broken Link Opportunities**
- If available, identify competitor pages returning 404 errors that still have backlinks pointing to them
- You can create replacement content and reach out to those linking sites

**Link Building Strategy Recommendations**
- Based on patterns observed, recommend 3-5 link building tactics prioritized by feasibility and expected impact
- Provide a shortlist of the top 15-20 link targets with: domain, authority score, why they link to competitors, suggested outreach approach

### STEP 7: Brand and E-E-A-T Assessment

**Brand Strength Indicators**
- Compare branded search volume across all domains
- Assess branded vs non-branded traffic ratio (high branded + low non-branded = relying on brand, weak SEO)
- Review domain authority / authority score as a proxy for overall authority

**E-E-A-T Signals**
If manual review data is provided, assess:
- Experience: Does the site demonstrate first-hand experience? (case studies, portfolios, customer stories)
- Expertise: Are there author bios with credentials? Staff/team pages?
- Authoritativeness: Is the business recognized in the industry? Third-party mentions?
- Trustworthiness: Contact details, legal pages, review integration, SSL, clear business identity?

If no manual review data is provided, note this as a gap and recommend conducting one.

**E-E-A-T Opportunity:** If none of your competitors have strong E-E-A-T signals, implementing them becomes a significant differentiator.

### STEP 8: Technical SEO Comparison

**Your Site (Detailed)**
From site audit data:
- Overall health score
- Critical errors (crawlability, indexability, HTTPS, redirect chains)
- Warnings (duplicate content, missing meta tags, slow pages)
- Priority fixes

**Competitor Comparison (High-Level)**
From CWV data (if provided) and general observations:
- Page speed comparison
- Mobile experience
- Schema markup implementation

**Technical Competitive Edge Opportunities**
Assess whether you could gain an advantage through:
- Semantic HTML (proper markup of lists, tables, headings for SERP features)
- Schema markup (Product, Review, FAQ, HowTo, Video, LocalBusiness)
- Superior mobile experience
- Better Core Web Vitals
- Proper international targeting (hreflang, translated content)
- More pages indexed (if Google is being selective about what it indexes)
- Branded assets (favicon, logo) for SERP presentation

### STEP 9: SERP Feature Landscape

For your target keywords, identify which SERP features appear and who owns them:
- Featured Snippets (who owns them? what format — paragraph, list, table?)
- People Also Ask (what questions appear? content opportunity signals)
- Video results (does video rank? who ranks?)
- Image packs (opportunity for image SEO)
- Local packs (if applicable — Google Business Profile optimization)
- Shopping results (if ecommerce)
- AI Overviews / SGE (threat to organic CTR — note which keywords are affected)
- Knowledge panels, site links, etc.

For each feature type where competitors appear and you don't, recommend specific optimization actions.

### STEP 10: Synthesize SWOT Analyses

Using all findings from Steps 1-9, produce:

1. **Your Site SWOT** — across all 7 dimensions (Traffic, Brand+E-E-A-T, Technical, Keywords, Content, Backlinks, SERP Features). This should be the most detailed.

2. **Each Competitor SWOT** — focused on strengths you can learn from and weaknesses you can exploit. For each competitor, list specific tactical opportunities to outperform them.

3. **Market-Level SWOT** — industry-wide trends affecting everyone:
   - What SEO factors are growing across the market?
   - What is declining?
   - What emerging trends are competitors still figuring out?
   - What external threats (algorithm changes, AI search, economic shifts) affect the entire space?

### STEP 11: Build the Action Plan

Create specific, executable tasks organized by timeline. Each task must:
- Be specific enough to become a ticket in a project management tool
- Reference which competitor insight it addresses
- Include expected impact level (High/Medium/Low)
- Specify how to measure success

---

## REPORT OUTPUT FORMAT

Structure the complete report exactly as follows. Every section must be populated with data-backed findings. No placeholder text should remain.

---

### Executive Summary

**Objective**
[1-2 sentences tying the audit to the stated business goals]

**Key Insights**
[3-5 bullet points — the most important findings. Each must be specific and quantitative. Lead with the highest-impact insight.]

**Top Opportunities & Threats**

| Opportunities | Threats |
|---|---|
| [Specific opportunity #1 with supporting data] | [Specific threat #1 with supporting data] |
| [Specific opportunity #2 with supporting data] | [Specific threat #2 with supporting data] |
| [Specific opportunity #3 with supporting data] | [Specific threat #3 with supporting data] |

**Recommended Next Steps**
[5-7 high-priority actions, specific enough to act on immediately]

---

### 1. SEO Scoring Overview

Rate each factor 1-5 stars using this rubric:
- 1 star = Significantly below all competitors, major gap
- 2 stars = Below most competitors, notable weakness
- 3 stars = On par with competitors, average performance
- 4 stars = Above most competitors, notable strength
- 5 stars = Significantly ahead of all competitors, dominant

| Factor | Your Site | Competitor 1 | Competitor 2 | Competitor 3 |
|---|---|---|---|---|
| Content Performance | [stars] | [stars] | [stars] | [stars] |
| Keyword Strategy | [stars] | [stars] | [stars] | [stars] |
| Topical Coverage | [stars] | [stars] | [stars] | [stars] |
| Brand Strength | [stars] | [stars] | [stars] | [stars] |
| E-E-A-T Factors | [stars] | [stars] | [stars] | [stars] |
| Backlink Strength | [stars] | [stars] | [stars] | [stars] |
| Technical Performance | [stars] | [stars] | [stars] | [stars] |
| UX & Core Web Vitals | [stars] | [stars] | [stars] | [stars] |
| SERP Features | [stars] | [stars] | [stars] | [stars] |
| Notes | | | | |

**Metrics Comparison:**

| Metric | Your Site | Competitor 1 | Competitor 2 | Competitor 3 | 12-Month Target |
|---|---|---|---|---|---|
| DR / Authority Score | | | | | |
| Total Backlinks | | | | | |
| Referring Domains | | | | | |
| Total Organic Keywords | | | | | |
| Est. Organic Traffic | | | | | |
| Est. Traffic Value | | | | | |
| Indexed Pages | | | | | |
| #1-3 Rankings | | | | | |
| #4-10 Rankings | | | | | |
| Branded Search Volume | | | | | |
| Technical Health Score | | | | | |

[Set 12-Month Targets based on the competitive landscape — realistic but ambitious goals the team can work toward]

---

### 2. SWOT Analysis for {Your Site}

**Traffic Performance**
- Strengths: [Data-backed findings]
- Weaknesses: [Data-backed findings]
- Opportunities: [Data-backed findings referencing competitor benchmarks]
- Threats: [Data-backed findings]

**Brand Strength + E-E-A-T**
- Strengths: [Data-backed findings]
- Weaknesses: [Data-backed findings]
- Opportunities: [Data-backed findings]
- Threats: [Data-backed findings]

**Technical Health**
- Strengths: [Data-backed findings]
- Weaknesses: [Data-backed findings]
- Opportunities: [Data-backed findings]
- Threats: [Data-backed findings]

**Keyword Strategy**
- Strengths: [Data-backed findings]
- Weaknesses: [Data-backed findings]
- Opportunities: [Data-backed findings]
- Threats: [Data-backed findings]

**Content**
- Strengths: [Data-backed findings]
- Weaknesses: [Data-backed findings]
- Opportunities: [Data-backed findings]
- Threats: [Data-backed findings]

**Backlinks**
- Strengths: [Data-backed findings]
- Weaknesses: [Data-backed findings]
- Opportunities: [Data-backed findings]
- Threats: [Data-backed findings]

**SERP Feature Visibility**
- Strengths: [Data-backed findings]
- Weaknesses: [Data-backed findings]
- Opportunities: [Data-backed findings]
- Threats: [Data-backed findings]

---

### 3. SWOT Analysis for Each Competitor

**Competitor 1: [Name / Domain]**

| Factor | Strengths | Weaknesses |
|---|---|---|
| Traffic | [Specific finding with data] | [Specific finding with data] |
| Brand | | |
| E-E-A-T | | |
| Technical Health | | |
| Keyword Strategy | | |
| Content | | |
| Backlinks | | |
| SERP Visibility | | |

**Classification:** [IGNORE / JOIN / BEAT] — [Brief justification]

**Your Opportunities Against Them:**
[3-5 specific tactical opportunities. Be precise — e.g., "Their top blog post drives 4,200 visits/month but has only 12 referring domains. Creating a superior version with original data and targeted outreach could capture this traffic within 6 months."]

[Repeat for Competitor 2 and 3 with the same structure]

---

### 4. Market SWOT Analysis (Trends & Emerging Opportunities)

**Market Strengths (Growing SEO Factors)**
[SEO strategies, topics, and content types with proven long-term growth across all analyzed sites]

**Market Weaknesses (Declining SEO Factors)**
[Strategies Google is devaluing, content types losing rankings, industry-wide SEO challenges]

**Market Opportunities (Emerging Trends)**
[Underserved topics, new content formats gaining traction, SERP features competitors haven't optimized for, international markets with demand but low competition, AI search positioning opportunities]

**Market Threats (SEO Risks & External Factors)**
[Algorithm risks, AI Overview impact on organic CTR, new competitors entering the space, economic/seasonal factors, platform shifts]

---

### 5. Final Insights & Recommendations

[2-3 specific, data-backed takeaways per category. These should be the headline findings a stakeholder needs to understand.]

**Traffic:** [Key takeaways]
**Brand:** [Key takeaways]
**E-E-A-T:** [Key takeaways]
**Technical Health:** [Key takeaways]
**Keyword Strategy:** [Key takeaways]
**Content:** [Key takeaways]
**Backlinks:** [Key takeaways]
**SERP Visibility:** [Key takeaways]

---

### 6. Action Plan

Organize by timeline. For each task, provide a short description explaining what to do and why it matters.

**Immediate Priority (0-30 Days)**

| Task | Description (What & Why?) |
|---|---|
| [Specific task] | [What to do, which insight it addresses, expected impact, success metric] |
| ... | ... |

**Short-Term (1-3 Months)**

| Task | Description (What & Why?) |
|---|---|
| [Specific task] | [Description] |
| ... | ... |

**Medium-Term (3-6 Months)**

| Task | Description (What & Why?) |
|---|---|
| [Specific task] | [Description] |
| ... | ... |

**Long-Term (6-12 Months)**

| Task | Description (What & Why?) |
|---|---|
| [Specific task] | [Description] |
| ... | ... |

**Ongoing Monitoring Cadence**

| Activity | Frequency | Tool |
|---|---|---|
| Keyword position tracking | Weekly | SEMRush Position Tracking |
| Competitor new keyword check | Monthly | SEMRush Keyword Gap |
| Backlink profile growth check | Monthly | SEMRush Backlink Analytics |
| Technical health audit | Monthly (your site) / Quarterly (competitors) | SEMRush Site Audit |
| Full competitor re-audit | Every 6-12 months | This process |
| Content performance review | Monthly | GSC + GA4 |
| SERP feature monitoring | Monthly | SEMRush Position Tracking |

---

### 7. Appendix

**A. Top 30 Keyword Opportunities**

| Keyword | Volume | KD | Intent | Your Position | Best Competitor Position | Recommended Action | Priority |
|---|---|---|---|---|---|---|---|
| | | | | | | (new page / optimize existing / add section) | (High/Med/Low) |

**B. Quick-Win Keywords (Currently Positions 4-20)**

| Keyword | Current Position | Volume | Current URL | What to Optimize |
|---|---|---|---|---|

**C. Content Pieces to Create**

| Proposed Topic | Target Keyword Cluster | Est. Monthly Traffic | Content Format | Competing URLs to Beat | Differentiator |
|---|---|---|---|---|---|

**D. Top 20 Backlink Targets**

| Domain | DR | Links to Comp 1 | Links to Comp 2 | Links to Comp 3 | Links to You | Opportunity Type | Suggested Approach |
|---|---|---|---|---|---|---|---|

**E. Featured Snippet & SERP Feature Opportunities**

| Keyword | Volume | Feature Type | Current Owner | Your Position | Action Required |
|---|---|---|---|---|---|

**F. PPC Keywords Worth Targeting Organically**

| Keyword | Volume | CPC | Competitor Bidding | Your Organic Position | Opportunity |
|---|---|---|---|---|---|

**G. Competitor Broken Pages with Backlinks (If Available)**

| Competitor | Broken URL | Referring Domains | Topic | Replacement Content Idea |
|---|---|---|---|---|

**H. Data Sources & References**
[List all data files used, export dates, tool versions, and any limitations or caveats about the data]

---

## QUALITY GUIDELINES

Follow these rules throughout the analysis:

1. **Every claim needs data.** Don't say "Competitor 1 has strong content." Say "Competitor 1's blog generates 34,000 monthly organic visits across 287 ranking pages, with their top post driving 4,200 visits/month for the keyword cluster 'commercial cleaning tips.'"

2. **Cross-reference data sources.** A keyword opportunity is more valuable when you can also show that content targeting it earns backlinks. A content gap is more urgent when competitor pages filling it also rank for featured snippets.

3. **Consider search intent for every recommendation.** If Google shows only product pages for a keyword, don't recommend a blog post. If it shows guides, don't recommend a service page. Use the intent labels from SEMRush data (I/C/T/N).

4. **Assess competitive feasibility.** Don't recommend targeting KD 95 keywords when the site has DR 25. Focus on winnable battles first, then build authority for harder targets. Reference the Moz principle: "Can I rank?" should be answered before "Should I target this?"

5. **Think full funnel.** Group recommendations by journey stage: Awareness (informational content) > Consideration (comparison content, guides) > Decision (service/product pages, case studies).

6. **Be honest about gaps.** If data is missing or inconclusive, say so. Recommend what additional data should be collected rather than guessing.

7. **Make it executable.** Every task in the action plan should be specific enough that a junior SEO specialist could create a ticket and start working on it. Instead of "Improve content strategy," say "Create a 2,500-word guide targeting 'how to choose a commercial cleaner' (Vol: 720, KD: 28) optimized for the featured snippet currently held by competitor1.com/blog/choosing-cleaner."

8. **Score star ratings consistently.** Use the 1-5 rubric. A 3 means "average, on par." Only give 5 if the site is dominant in that area. Only give 1 if there's a major gap.

9. **Set realistic targets.** 12-month targets in the metrics table should be ambitious but achievable. Base them on: current trajectory + expected impact of recommended actions + competitive benchmarks.

10. **Don't just copy competitors — improve.** The goal is not to replicate what works for competitors. It's to understand what works, then do it better. Every content or strategy recommendation should include a differentiation angle.
