# CLAUDE.md - Project Overview for AI Assistants

## Project Identity

**Repository**: gemini-advanced-5-use-cases
**Purpose**: Collection of 5 production-ready prompt templates demonstrating Google Gemini Advanced's unique capabilities for business automation and content creation
**Status**: Active Development
**Last Updated**: 2025-11-16

## Quick Context

This repository contains battle-tested prompt templates that leverage Gemini Advanced's special features (YouTube integration, Google Search, Google Maps) to solve real business problems. All prompts emphasize verification and real data over AI hallucination.

## Repository Structure

```
gemini-advanced-5-use-cases/
├── research.md                                    # Gemini Advanced pricing & trial info
├── 1_repurpose_youtube_content/                  # 3-phase YouTube content workflow
│   ├── prompt_1.md                               # Video identification
│   ├── prompt_2.md                               # Transcript verification
│   └── prompt_3.md                               # Social media post generation
├── 2_youtube_trend_finder_and_idea_generator/    # Content creator trend analysis
│   └── prompt.md                                 # Channel analysis & video ideas
├── 3_customized_ai_research_and_outreach/        # Channel discovery & outreach
│   └── prompt.md                                 # Research + personalized messaging
├── 4_lead_scraper/                               # Skool community lead generation
│   ├── phase1-prompt.md                          # Community discovery
│   ├── phase2-prompt.md                          # Contact enrichment
│   └── results.csv                               # Real output (6 validated leads)
└── 5_local_business_seo_analysis/                # SEO audit report generator
    └── prompt.md                                 # Multi-source SEO analysis
```

## Use Cases Overview

### 1. Repurpose YouTube Content
**Problem**: Content creators need to repurpose video content for social media
**Solution**: 3-phase workflow that identifies latest video, extracts transcript, and generates ghostwritten posts
**Key Feature**: Built-in verification steps to prevent hallucination
**Output**: Short and detailed social media posts in creator's voice

### 2. YouTube Trend Finder & Idea Generator
**Problem**: Content creators struggle to find trending topics in their niche
**Solution**: Analyzes channel + deep trending search + performance-based recommendations
**Key Feature**: Filters videos by view-to-subscriber ratio to identify viral content
**Output**: 7+ video ideas with supporting trend data and inspiration links

### 3. Customized AI Research and Outreach
**Problem**: Cold outreach requires time-consuming research and personalization
**Solution**: Discovers similar channels, extracts contact info, generates custom messages
**Key Feature**: Multi-platform outreach (email, LinkedIn, X) with content-based personalization
**Output**: 10 qualified leads with tailored outreach messages

### 4. Lead Scraper
**Problem**: Finding and enriching leads from niche communities is manual work
**Solution**: 2-phase scraping: community discovery + contact enrichment
**Key Feature**: Multiple validation sources required for each contact detail
**Output**: CSV with community data + creator contact information
**Status**: ✅ Proven with real results (see results.csv)

### 5. Local Business SEO Analysis
**Problem**: Local businesses need SEO audits but can't afford consultants
**Solution**: Multi-source data collection + expert-level analysis + actionable recommendations
**Key Feature**: Combines Google Search + Maps data for comprehensive local SEO view
**Output**: Lead magnet-quality SEO report with quantitative metrics

## Technical Approach

### Anti-Hallucination Strategy
All prompts include explicit instructions to prevent AI fabrication:
- "Do not fabricate video details—only return real, verifiable information"
- "Use multiple Google searches" and "perform multiple independent searches"
- "Only include valid, real results"
- Required verification steps and cross-checking
- Fallback to "N/A" when data cannot be verified

### Multi-Phase Workflows
Complex tasks are broken into sequential phases:
- Each phase has single responsibility
- Output from one phase becomes input to next
- Allows for human review and intervention
- Reduces cognitive load on AI model

### Output Formats
- **CSV**: Structured data for lead generation (Use Cases 3, 4)
- **Markdown**: Formatted content for reports and posts (Use Cases 1, 2, 5)
- **Character counts**: Precision metrics where needed (SEO meta tags)

## Development History

Based on git commit history:
1. Initial prompts created for all 5 use cases
2. Iterative refinement ("Prompt 2 working great", "prompt 1 is golden")
3. Phase-based improvements ("phase 4 pretty much done", "Prompt 5 is good to go!")
4. Recent updates to improve effectiveness ("quick improvement", "update first example")

**Evidence of Success**: results.csv contains real, validated lead data from Use Case 4

## Known Limitations

1. **Manual Execution**: All prompts require copy/paste into Gemini Advanced
2. **Gemini Advanced Only**: Requires $20/month subscription
3. **No Automation**: No programmatic execution available
4. **Rate Limits**: Subject to Gemini Advanced usage limits
5. **Data Quality**: Dependent on publicly available information
6. **Incomplete Results**: results.csv shows 6 leads vs expected 10+ (may indicate difficulty finding qualifying leads)

## Best Practices When Using These Prompts

1. **Read the entire prompt first** - Understand the full workflow before starting
2. **Prepare inputs** - Have channel names, URLs, or business names ready
3. **Follow phases sequentially** - Don't skip steps in multi-phase workflows
4. **Verify outputs** - Cross-check generated data against sources
5. **Respect privacy** - Only use publicly available information
6. **Customize as needed** - Adapt prompts to your specific use case
7. **Save outputs** - Export CSVs and markdown reports for your records

## Future Roadmap

### Phase 1: Documentation (Current)
- [ ] Add comprehensive README.md
- [x] Create CLAUDE.md
- [ ] Add example outputs for each use case
- [ ] Create quick-start guides

### Phase 2: Expansion
- [ ] Add 5 more use cases (target: 10 total)
- [ ] Create video tutorials
- [ ] Build results showcase

### Phase 3: Automation
- [ ] Develop API integration scripts
- [ ] Build web interface for non-technical users
- [ ] Create CRM integration guides

## Getting Started

1. **Get Access**: Sign up for Gemini Advanced ($20/month or use 4-month trial)
2. **Choose Use Case**: Pick one of the 5 use cases based on your needs
3. **Review Prompt**: Read the complete prompt file
4. **Prepare Data**: Gather required inputs (URLs, business names, etc.)
5. **Execute**: Copy prompt into Gemini Advanced and follow instructions
6. **Export Results**: Save outputs in specified format (CSV or markdown)

## Support & Contribution

**Issues**: Track what doesn't work and report findings
**Improvements**: Test prompt variations and document results
**New Use Cases**: Propose additional business automation scenarios

## Context for AI Assistants

When helping with this repository:
- **Don't modify working prompts** without good reason - they've been refined through testing
- **Maintain anti-hallucination safeguards** - verification is critical
- **Preserve output formats** - downstream tools may depend on CSV/markdown structure
- **Test before committing** - these prompts are used in production
- **Document changes** - explain why prompt modifications improve results

## Cost Considerations

**Gemini Advanced**: $20/month or $0 with 4-month trial (see research.md)
**ROI Examples**:
- Lead scraper: $20/month vs $500+ for lead list purchase
- SEO analysis: $20/month vs $500+ per SEO audit
- Content repurposing: $20/month vs $300+ for ghostwriter

## Success Metrics

**Use Case 4 (Lead Scraper)**:
- Successfully scraped 6 verified Skool communities
- Extracted contact information across 3 platforms (email, LinkedIn, Twitter)
- All data validated through multiple sources
- CSV export ready for CRM import

This demonstrates the prompts work in production scenarios with real data.
