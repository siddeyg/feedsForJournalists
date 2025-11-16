# feedsForJournalists - Project Analysis

**Analysis Date:** 2025-11-16
**Analyzed By:** Claude (Sonnet 4.5)
**Project Repository:** https://github.com/scripting/feedsForJournalists

---

## Executive Summary

**feedsForJournalists** is a community-curated, open-source collection of RSS/Atom feeds specifically selected for journalists. Created by Dave Winer in 2018, this data-driven project maintains a list of 129+ high-quality news sources in dual formats (OPML and plain text) for maximum compatibility with RSS readers and aggregation tools.

### Key Characteristics
- **Type:** Data repository (no code)
- **Primary Use:** News feed aggregation for journalists
- **Formats:** OPML 2.0 + Plain Text
- **License:** MIT
- **Contribution Model:** Open source via GitHub

---

## Project Structure

```
feedsForJournalists/
├── LICENSE                        # MIT License (2018 Dave Winer)
├── readme.md                      # Project documentation & philosophy
├── list.opml                      # RSS feeds in OPML format (129 feeds)
└── list.txt                       # RSS feeds in plain text (130 URLs)
```

### File Sizes
- **list.opml:** 14 KB (140 lines)
- **list.txt:** 6.0 KB (130 lines)
- **readme.md:** 3.5 KB
- **LICENSE:** 1.5 KB
- **Total:** 176 KB

---

## Purpose & Functionality

### Core Mission
Create an open-source, curated list of RSS feeds that journalists should follow to stay informed. The project uses collaborative methodology to crowdsource high-quality news source recommendations.

### Key Features
1. **Community-Curated:** Open contributions via GitHub issues and pull requests
2. **Dual Format Support:** OPML for RSS readers, plain text for manual/scripted use
3. **Quality Focus:** Curated selection of professional news sources
4. **Neutral Perspective:** Includes diverse viewpoints for comprehensive coverage
5. **RSS Aggregator Ready:** Compatible with River5 and other aggregation tools

### Inclusion Philosophy
Feeds are included not because of agreement or disagreement with their viewpoint, but because they provide information that an informed person should be aware of. The criteria are neutral and inclusive.

---

## Data Files Analysis

### list.opml (OPML 2.0 Format)

**Structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <head>
    <title>Feeds for Journalists list in OPML</title>
    <link>https://github.com/scripting/feedsForJournalists</link>
    <dateCreated>Wed, 17 Jan 2018 18:18:39 GMT</dateCreated>
    <dateModified>Fri, 19 Jan 2018 21:49:06 GMT</dateModified>
  </head>
  <body>
    <outline type="rss" xmlUrl="..." text="..." />
    <!-- 129 feed entries -->
  </body>
</opml>
```

**Features:**
- Well-formed XML with UTF-8 encoding
- Standardized OPML 2.0 format
- Metadata: creation date, modification date, project link
- Each feed: RSS URL + human-readable title
- Flat structure (no folders/categories)

### list.txt (Plain Text Format)

**Structure:**
- One URL per line
- Simple HTTP/HTTPS feed URLs
- 130 total entries
- No metadata or descriptions
- Blank line at end

**Advantages:**
- Easy manual editing
- Version control friendly
- Simple text parsing for scripts
- Accessible to non-technical contributors

---

## Feed Coverage Statistics

### By the Numbers
| Metric | Value |
|--------|-------|
| Total Feeds | 129 (OPML) / 130 (TXT) |
| Format Types | RSS 2.0, Atom |
| Geographic Scope | International |
| Content Categories | News, Politics, Business, Tech, Arts, Science |

### Major News Organizations

**New York Times** (16 feeds)
- Politics, Books, Arts, Science, Sports, World, Regional sections

**Washington Post** (10 feeds)
- Politics, National, World, Entertainment, Sports

**The Guardian** (12 feeds)
- Books, Business, UK News, World, Arts, Music

**BBC News** (6 feeds)
- Business, Entertainment, Technology, Science, World

**Associated Press** (4 feeds)
- Top Headlines, Politics, Business, Technology

**Others:**
- Reuters (2 feeds)
- CBC Canada (4 feeds)
- NPR, Politico, Al Jazeera, Deutsche Welle
- Axios, Talking Points Memo, ThinkProgress

### Technology & Analysis
- Hacker News
- Techmeme
- Engadget
- Motherboard
- Stratechery (Ben Thompson)
- Benedict Evans

### Commentary & Opinion
- James Fallows (Atlantic)
- Paul Krugman (NYT)
- George Lakoff
- Om Malik
- Dave Winer

### Media & Journalism Focus
- Nieman Lab
- PressThink
- Poynter
- MediaShift
- Mediagazer

---

## Architecture Overview

### System Design

```
┌─────────────────────────────────────────┐
│  feedsForJournalists Repository         │
│  GitHub: scripting/feedsForJournalists  │
└──────────────┬──────────────────────────┘
               │
        ┌──────┴───────────┐
        │                  │
    ┌───▼───┐        ┌─────▼────┐
    │ Data  │        │ Version  │
    │ Layer │        │ Control  │
    └───┬───┘        └──────────┘
        │
   ┌────┴─────┐
   │          │
┌──▼───┐  ┌──▼───┐
│OPML  │  │ TXT  │
│List  │  │ List │
└──┬───┘  └──┬───┘
   │         │
   └────┬────┘
        │
┌───────▼────────────────┐
│ RSS/Atom Feed URLs     │
│ (129-130 curated feeds)│
└────────┬───────────────┘
         │
    ┌────┴──────────────┐
    │                   │
┌───▼────────┐   ┌──────▼──────┐
│RSS Readers │   │ Aggregators │
│(any OPML)  │   │ (River5)    │
└────────────┘   └─────────────┘
```

### Data Flow

1. **Input:** Community suggestions via GitHub issues/PRs
2. **Review:** Editorial evaluation against inclusion criteria
3. **Maintenance:** Dual-format storage (OPML + TXT)
4. **Distribution:** GitHub repository, OPML subscriptions
5. **Consumption:** RSS readers, River5, custom scripts

### Key Architectural Decisions

#### 1. Minimal Dependencies
- No code implementation required
- Pure data repository
- No frameworks or libraries
- Maximum simplicity and accessibility

#### 2. Dual Format Strategy
- **OPML:** For RSS readers with subscription import
- **Plain Text:** For manual editing and scripting
- **Benefit:** Maximum compatibility and flexibility

#### 3. Flat Structure
- No hierarchical folders or categories
- All 129+ feeds at same level
- Simplifies maintenance and consumption

#### 4. Open Contribution Model
- Low barrier to entry (GitHub issues)
- Technical users can submit pull requests
- Community-driven curation
- Transparent change history via Git

#### 5. Version Control Integration
- Git tracks all changes with full history
- 50 commits showing evolution
- Automated commit messages ("OPML updated")
- Enables rollback and auditing

---

## Technologies Used

### Core Standards
- **RSS (Really Simple Syndication):** Primary feed format
- **Atom:** Alternative syndication format
- **OPML 2.0:** XML-based subscription list format

### Tools & Services
- **GitHub:** Repository hosting, collaboration, issue tracking
- **Git:** Version control and change management
- **RSS Feed Readers:** Universal compatibility (Feedly, NewsBlur, etc.)
- **River5:** Related aggregation software by Dave Winer
- **FeedBurner:** Used by many included news sources

### No Programming Dependencies
This is a data-centric project with no code implementation. It's purely a curated data repository, making it universally accessible without requiring any specific programming environment.

---

## Git History & Maintenance

### Repository Statistics
- **Total Commits:** 50
- **Primary Contributor:** Dave Winer
- **First Commit:** January 17, 2018
- **Last Update:** January 19, 2018
- **Current Branch:** claude/analyze-and-document-01Bjuc8hWFPwKJXBf4jN96JM

### Commit Patterns
- Majority: "OPML updated" (automated updates)
- Some: "." (minor formatting/automation)
- Indicates automated synchronization between formats
- Regular maintenance and feed updates

### Remote Configuration
- **URL:** http://local_proxy@127.0.0.1:25557/git/siddeyg/feedsForJournalists
- **Status:** Clean working directory
- **Recent Commits:**
  - 7c14aaa OPML updated
  - 3ae0cfb .
  - a5d88e0 OPML updated

---

## Related Ecosystem

### River5
River5 is Dave Winer's river of news aggregation software. It aggregates feeds into a continuous, chronological stream format (a "river" of news). The feedsForJournalists list is designed to work seamlessly with River5.

### scripting.com
Dave Winer's main blog and platform for discussing news aggregation, RSS, and journalism technology.

### Radio3.io
Platform that hosts some of the feeds referenced in the list.

---

## Use Cases

### 1. Journalists & Reporters
Import the OPML file into any RSS reader to follow comprehensive news coverage from diverse sources.

### 2. News Aggregation
Use with River5 or similar tools to create a personalized news river.

### 3. Research & Analysis
Track news coverage across multiple sources for media research or analysis.

### 4. Custom Applications
Parse list.txt to build custom news aggregation or monitoring tools.

### 5. Educational Settings
Use as a curated list for journalism students to understand key news sources.

---

## Contributing

### How to Contribute

#### Option 1: GitHub Issues (Simple)
1. Open an issue at the repository
2. Suggest a feed URL with description
3. Explain why it's relevant for journalists

#### Option 2: Pull Request (Technical)
1. Fork the repository
2. Add feed URL to both list.txt and list.opml
3. Submit pull request with explanation

### Inclusion Criteria
- Professional news or information source
- Relevant to journalism or informed citizenry
- Active and regularly updated
- RSS/Atom feed available
- Neutral evaluation (diverse perspectives welcome)

---

## Strengths & Advantages

### 1. Simplicity
- No complex dependencies
- Easy to understand and use
- Low maintenance overhead

### 2. Compatibility
- Works with any RSS reader
- OPML is universal standard
- Plain text is universally accessible

### 3. Open Source
- MIT License allows free use
- Community can fork and customize
- Transparent development process

### 4. Quality Curation
- Editorial oversight ensures quality
- Community feedback improves selection
- Diverse perspectives represented

### 5. Longevity
- No code to maintain or update
- Standards-based (RSS, OPML)
- Future-proof data format

---

## Potential Improvements

### 1. Categorization
Add folders/categories to OPML for better organization:
- By topic (Politics, Business, Technology)
- By geography (US, International)
- By publication type (Mainstream, Alternative, Specialized)

### 2. Feed Validation
Implement automated feed health checks:
- Verify URLs are active
- Check for feed format errors
- Monitor for SSL/HTTPS issues

### 3. Update Frequency
- Last update was 2018 (8 years ago)
- Many feeds may have changed or moved
- Regular maintenance needed

### 4. Metadata Enhancement
Add more information to each feed:
- Description/summary
- Primary topics covered
- Geographic focus
- Update frequency
- Political lean (for transparency)

### 5. Automation Scripts
Create helper tools:
- Sync script between TXT and OPML
- Feed validation script
- OPML categorization tool
- Duplicate detection

### 6. Documentation
- Add CHANGELOG for tracking updates
- Create CONTRIBUTING.md with guidelines
- Document feed evaluation criteria
- Add examples of good/bad candidates

---

## Technical Considerations

### Feed Format Details

**RSS 2.0 Example:**
```xml
<outline type="rss"
         xmlUrl="http://www.nytimes.com/services/xml/rss/nyt/Politics.xml"
         text="NYT > Politics" />
```

**Atom Format Example:**
```xml
<outline type="rss"
         xmlUrl="https://www.theguardian.com/world/rss"
         text="The Guardian - World news" />
```

### Character Encoding
- OPML uses UTF-8 encoding
- HTML entities used for special characters (&amp; for &)
- Proper XML declaration included

### Data Synchronization
- list.txt and list.opml should stay in sync
- Current count discrepancy (129 vs 130) suggests manual maintenance
- Could benefit from automated sync tool

---

## Comparison with Alternatives

### vs. Manual Bookmark Lists
- **Advantage:** OPML is importable to RSS readers
- **Advantage:** Version controlled history
- **Advantage:** Community contributions

### vs. Proprietary Feed Collections
- **Advantage:** Open source and free
- **Advantage:** Transparent curation process
- **Advantage:** No vendor lock-in

### vs. Individual Discovery
- **Advantage:** Curated quality selection
- **Advantage:** Diverse perspectives pre-selected
- **Advantage:** Time-saving for new journalists

---

## License & Legal

### MIT License
- **Copyright:** 2018 Dave Winer
- **Permissions:** Commercial use, modification, distribution, private use
- **Conditions:** License and copyright notice must be included
- **Limitation:** No liability or warranty

### Feed Content
- Feeds themselves are owned by respective publishers
- This project only curates URLs, not content
- Users must respect individual feed terms of service

---

## Maintenance Status

### Current State
- **Last Update:** January 19, 2018
- **Age:** 8 years
- **Active Development:** Appears inactive since 2018
- **Feed Health:** Unknown (requires validation)

### Recommendations
1. Audit all feed URLs for availability
2. Update or remove dead feeds
3. Add new relevant sources from 2018-2025
4. Consider adding social media news sources
5. Update documentation with current dates

---

## Conclusion

**feedsForJournalists** is an elegant, minimalist solution to a real problem: helping journalists find quality news sources. Its strength lies in simplicity—no code, just curated data in universal formats. While it appears to need maintenance updates since 2018, the core concept remains valuable and the architecture is sound.

The project exemplifies effective use of open source methodology for knowledge curation. Its dual-format approach (OPML + plain text) maximizes accessibility, and the MIT license ensures anyone can use, modify, or build upon it.

For journalists, researchers, or news enthusiasts, this list provides an excellent starting point for comprehensive news coverage. The inclusion of diverse perspectives and international sources makes it particularly valuable in today's media landscape.

---

## Summary Statistics

| Category | Value |
|----------|-------|
| Project Type | Data Repository |
| Total Feeds | 129-130 |
| File Count | 4 (excluding .git) |
| Total Size | 176 KB |
| Code Files | 0 |
| License | MIT |
| Created | January 2018 |
| Last Update | January 2018 |
| Commits | 50 |
| Contributors | 1 (Dave Winer) |
| Geographic Coverage | International |
| Primary Language | None (data only) |
| Dependencies | None |

---

## References

- **Repository:** https://github.com/scripting/feedsForJournalists
- **Creator:** Dave Winer (scripting.com)
- **Related Project:** River5 (news aggregation software)
- **Format Standard:** OPML 2.0 Specification
- **Syndication Standards:** RSS 2.0, Atom

---

*This analysis was generated by Claude (Sonnet 4.5) on November 16, 2025, based on the current state of the repository.*
