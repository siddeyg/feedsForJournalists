# Contributing to feedsForJournalists

Thank you for your interest in contributing to feedsForJournalists! This guide will help you understand how to suggest feeds, submit contributions, and participate in the community.

---

## Table of Contents

1. [How to Contribute](#how-to-contribute)
2. [Feed Selection Criteria](#feed-selection-criteria)
3. [Submission Methods](#submission-methods)
4. [Review Process](#review-process)
5. [Community Guidelines](#community-guidelines)

---

## How to Contribute

There are several ways to contribute to feedsForJournalists:

### 1. Suggest New Feeds
Recommend high-quality RSS/Atom feeds that would benefit journalists

### 2. Report Broken Feeds
Let us know if feeds are no longer working or have moved

### 3. Improve Documentation
Help enhance guides, examples, and explanations

### 4. Share Usage Stories
Tell us how you use the feed list in your work

### 5. Spread the Word
Share the project with fellow journalists and news consumers

---

## Feed Selection Criteria

### Core Philosophy

> "A feed is included not because we agree or disagree, all its inclusion means is we believe that an informed person would want to be aware of the perspective or information it provides."

This means we prioritize **informational value over editorial agreement**.

### Quality Standards

Feeds should meet these criteria:

#### 1. Journalistic Merit
- **Professional journalism:** Established news organizations or credible journalists
- **Original reporting:** Not just aggregation or curation
- **Regular updates:** Active publication schedule
- **Editorial standards:** Fact-checking, corrections policy, accountability

#### 2. Technical Requirements
- **Valid RSS/Atom feed:** Must return proper XML
- **Reliable hosting:** Consistent availability (not frequently down)
- **Proper encoding:** UTF-8, well-formed XML
- **Reasonable volume:** Not overwhelming (avoid feeds with 100+ posts/day)

#### 3. Informational Value
- **Unique perspective:** Adds something not covered by existing feeds
- **Quality over quantity:** Thoughtful content, not clickbait
- **Relevance to journalism:** Useful for professional journalists or informed readers
- **Credibility:** Trustworthy source with established reputation

#### 4. Diversity Considerations
- **Geographic diversity:** Sources from different regions
- **Political spectrum:** Representing various viewpoints
- **Topic diversity:** Different beats and specializations
- **Format diversity:** News, analysis, long-form, specialized

### What We Look For

**Preferred:**
- Major news organizations (NYT, BBC, Reuters, AP, etc.)
- Established journalists with strong reputations
- Specialized journalism publications (Nieman Lab, CJR, Poynter)
- Quality analysis and commentary
- International perspectives
- Beat-specific sources (tech, politics, science, etc.)

**Generally Avoided:**
- Personal blogs without journalistic background
- Highly partisan sources without factual reporting
- Aggregators without original content (unless uniquely valuable)
- Feeds with excessive advertising or sponsored content
- Inactive feeds (not updated in months)
- Duplicate feeds (same content, different URLs)

### Edge Cases

**Question:** What about opinion/partisan sources?

**Answer:** Opinion and partisan sources are included if they provide valuable perspective, even if controversial. Examples: National Review (conservative), The Nation (progressive), Reason (libertarian). The goal is to expose informed readers to diverse viewpoints.

**Question:** What about aggregators like Hacker News?

**Answer:** High-quality aggregators are included if they provide curation value. Hacker News (filtered for 200+ points) and Memeorandum are good examples.

**Question:** What about individual journalists vs. organizations?

**Answer:** Both are valuable. Paul Krugman, James Fallows, and Benedict Evans are examples of individual journalists with included feeds.

---

## Submission Methods

### Method 1: GitHub Issue (Recommended for Most Users)

**Best for:** Non-technical users, simple suggestions

**Steps:**

1. **Go to the suggestion thread:**
   https://github.com/scripting/feedsForJournalists/issues/3

2. **Post a comment with:**
   - Feed name/title
   - Feed URL (the RSS/Atom XML URL, not the website URL)
   - Brief explanation (why it should be included)

**Example:**
```
**Feed:** ProPublica
**URL:** https://www.propublica.org/feeds/propublica/main
**Reason:** ProPublica is a nonprofit newsroom that produces investigative journalism in the public interest. They've won multiple Pulitzer Prizes and focus on accountability journalism.
```

3. **Wait for community discussion** (optional)
4. **Maintainer will review and add if appropriate**

### Method 2: Pull Request (For Technical Users)

**Best for:** Developers, those comfortable with Git

**Steps:**

#### Step 1: Fork the Repository
```bash
# Go to https://github.com/scripting/feedsForJournalists
# Click "Fork" button (top right)
```

#### Step 2: Clone Your Fork
```bash
git clone https://github.com/YOUR-USERNAME/feedsForJournalists.git
cd feedsForJournalists
```

#### Step 3: Create a Branch
```bash
git checkout -b add-feed-propublica
```

#### Step 4: Edit Files

**Edit `list.txt`:**
```bash
# Add the feed URL to list.txt
echo "https://www.propublica.org/feeds/propublica/main" >> list.txt

# Sort alphabetically (optional but nice)
sort list.txt -o list.txt
```

**Edit `list.opml`:**
```xml
<!-- Add new <outline> entry in the <body> section -->
<outline type="rss"
         xmlUrl="https://www.propublica.org/feeds/propublica/main"
         text="ProPublica" />
```

#### Step 5: Commit Changes
```bash
git add list.txt list.opml
git commit -m "Add ProPublica feed

ProPublica is a nonprofit newsroom producing investigative journalism.
Multiple Pulitzer Prize winner, focused on accountability reporting."
```

#### Step 6: Push to Your Fork
```bash
git push origin add-feed-propublica
```

#### Step 7: Create Pull Request
1. Go to your fork on GitHub
2. Click "Compare & pull request"
3. Fill in title and description
4. Click "Create pull request"

**Pull Request Template:**
```
## Feed Addition

**Feed Name:** ProPublica
**Feed URL:** https://www.propublica.org/feeds/propublica/main
**Website:** https://www.propublica.org/

### Why this feed should be included:

ProPublica is a nonprofit newsroom that produces investigative journalism in the public interest. They have won multiple Pulitzer Prizes and focus on accountability journalism, making them a valuable source for journalists.

### Checklist:

- [x] Feed URL is valid and returns RSS/Atom XML
- [x] Feed is regularly updated
- [x] Source meets quality standards
- [x] Added to both list.txt and list.opml
- [x] No duplicate entry exists
```

---

## Review Process

### How Suggestions Are Evaluated

1. **Community Discussion (Optional)**
   - Other users may comment on the suggestion
   - Discussion of feed quality and relevance
   - Usually 0-7 days

2. **Maintainer Review**
   - Dave Winer (or designated maintainers) reviews the suggestion
   - Checks technical validity (feed works, returns valid XML)
   - Evaluates against selection criteria
   - Considers community feedback

3. **Decision**
   - **Accepted:** Feed is added to both list.txt and list.opml
   - **Declined:** Explanation provided (doesn't meet criteria, duplicate, etc.)
   - **Deferred:** Needs more discussion or information

4. **Integration**
   - Feed added to repository
   - Commit message: "OPML updated" (standard practice)
   - Change appears in git history

### Timeline

- **Simple additions:** 1-7 days
- **Controversial suggestions:** May take longer for discussion
- **Pull requests:** Often faster if well-documented

### Appeals

If your suggestion is declined and you disagree:
1. Respond politely with additional context
2. Provide evidence of feed quality/value
3. Engage constructively with feedback
4. Respect final decision by maintainers

---

## Community Guidelines

### Code of Conduct

1. **Be Respectful**
   - Treat others with courtesy and professionalism
   - Disagree without being disagreeable
   - No personal attacks or harassment

2. **Be Constructive**
   - Provide thoughtful feedback
   - Explain reasoning clearly
   - Focus on feed quality, not politics

3. **Be Collaborative**
   - This is a community project
   - Value diverse perspectives
   - Help others understand RSS and feed curation

4. **Be Patient**
   - Maintainers are volunteers
   - Review takes time
   - Not all suggestions will be accepted

### Discussion Etiquette

**Good Example:**
> "I'd like to suggest adding The Marshall Project (https://www.themarshallproject.org/rss). They focus on criminal justice journalism and have won several awards. Their investigative reporting fills a gap in the current feed list."

**Poor Example:**
> "You MUST add this feed! It's way better than the biased sources you already have."

### Reporting Issues

**For Broken Feeds:**
```
**Feed Name:** [Name from OPML]
**Feed URL:** [URL from list]
**Issue:** Returns 404 / Invalid XML / Not updated since [date]
**Suggested Action:** Remove or update URL to [new URL]
```

**For Duplicate Feeds:**
```
**Duplicate:** [Feed 1 name] and [Feed 2 name]
**URLs:** [URL 1] and [URL 2]
**Note:** Both appear to be the same content from [source]
**Suggested Action:** Keep [preferred one], remove the other
```

---

## Special Contribution Opportunities

### 1. Feed Categories

Help organize feeds into categories:
- Propose categorization scheme
- Tag feeds with topics/regions
- Create category-specific OPML files

### 2. International Expansion

Suggest feeds for international journalists:
- Non-English sources
- Regional focus (Asian, African, Latin American, etc.)
- Multi-language news sources

### 3. Specialized Lists

Create focused sublists:
- Science journalism feeds
- Investigative journalism feeds
- Local journalism feeds
- Data journalism feeds

### 4. Quality Monitoring

Help maintain feed quality:
- Test feeds for validity
- Report dead or moved feeds
- Track update frequency
- Monitor for quality degradation

### 5. Documentation

Improve project documentation:
- Usage tutorials
- Integration examples
- Translation to other languages
- Video tutorials or screencasts

---

## Technical Contributions

### Validation Scripts

Create tools to validate feed list:

```python
# Example: Feed validator
import feedparser
import requests

def validate_feed(url):
    try:
        response = requests.head(url, timeout=10)
        if response.status_code != 200:
            return False, f"HTTP {response.status_code}"

        feed = feedparser.parse(url)
        if feed.bozo:
            return False, f"Parse error: {feed.bozo_exception}"

        return True, "Valid"
    except Exception as e:
        return False, str(e)

# Use to check all feeds in list.txt
```

### Automation Tools

Build tools to help maintain the list:
- OPML generators from list.txt
- Duplicate detection
- Feed health monitoring
- Update frequency tracking

### Format Conversions

Create converters to other formats:
- JSON Feed List
- CSV export
- Database import scripts
- API wrappers

---

## Recognition

Contributors are valued members of the community. While the project doesn't have formal recognition systems, your contributions:

- Help journalists worldwide access quality information
- Improve the collective knowledge base
- Strengthen the RSS ecosystem
- Contribute to open-source culture

Thank you for contributing! 🙏

---

## Questions?

**For feed suggestions:** Use GitHub Issue #3
**For technical questions:** Open a new GitHub issue
**For general inquiries:** Contact Dave Winer via his blog

---

**Document Version:** 1.0
**Last Updated:** November 16, 2025
**Maintainer:** feedsForJournalists project
