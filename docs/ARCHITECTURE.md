# feedsForJournalists - Architecture Documentation

**Document Version:** 1.0
**Last Updated:** November 16, 2025

---

## Table of Contents

1. [Overview](#overview)
2. [Data Formats](#data-formats)
3. [File Structure](#file-structure)
4. [Data Flow](#data-flow)
5. [Update Workflow](#update-workflow)
6. [Integration Patterns](#integration-patterns)
7. [Quality Assurance](#quality-assurance)

---

## Overview

### Architectural Philosophy

feedsForJournalists follows a **data-first, code-less architecture**. This is not a traditional software application but rather a curated dataset with the following principles:

- **Simplicity over complexity:** Plain text and XML, no programming languages
- **Standards over innovation:** OPML 2.0 and RSS standards
- **Longevity over trends:** Formats that will remain usable for decades
- **Accessibility over features:** No barriers to entry or use

### System Type

**Classification:** Static data repository
**Runtime:** None (data-only)
**Dependencies:** None
**Build process:** None

This is fundamentally a **curated dataset** rather than an application, making it extremely maintainable and future-proof.

---

## Data Formats

### 1. OPML Format

**File:** `list.opml`
**Standard:** OPML 2.0 (Outline Processor Markup Language)
**Encoding:** UTF-8
**Size:** 13,963 bytes (140 lines)

#### Structure

```xml
<?xml version="1.0"?>
<opml version="2.0">
  <head>
    <title>Feeds for Journalists list in OPML</title>
    <link>https://github.com/scripting/feedsForJournalists</link>
    <dateCreated>Wed, 17 Jan 2018 18:18:39 GMT</dateCreated>
    <dateModified>Fri, 19 Jan 2018 21:49:06 GMT</dateModified>
  </head>
  <body>
    <outline type="rss" xmlUrl="http://feeds.bbci.co.uk/news/rss.xml" text="BBC News - Home" />
    <outline type="rss" xmlUrl="http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml" text="NYT > Politics" />
    <!-- ... 130+ more entries ... -->
  </body>
</opml>
```

#### Element Specifications

**`<head>` Elements:**
- `<title>`: Human-readable list name
- `<link>`: Project URL (repository)
- `<dateCreated>`: RFC 822 formatted creation timestamp
- `<dateModified>`: RFC 822 formatted last modification timestamp

**`<outline>` Attributes:**
- `type`: Always "rss" (even for Atom feeds - standard practice)
- `xmlUrl`: Feed URL (required, must be valid HTTP/HTTPS URL)
- `text`: Display name for feed (human-readable)

#### Validation Criteria

Valid OPML must:
1. Be well-formed XML
2. Have version="2.0" in root element
3. Contain `<head>` and `<body>` sections
4. Each `<outline>` must have type, xmlUrl, and text attributes
5. All URLs must use http:// or https:// schemes

### 2. Plain Text Format

**File:** `list.txt`
**Format:** Newline-delimited URLs
**Encoding:** ASCII/UTF-8
**Size:** 5,977 bytes (130 lines)

#### Structure

```
http://feeds.bbci.co.uk/news/rss.xml
http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml
http://feeds.washingtonpost.com/rss/politics
http://www.npr.org/rss/rss.php?id=1014
```

#### Specifications

- **One URL per line**
- **No comments or metadata**
- **No blank lines** (each line is a valid feed URL)
- **URL format:** Must start with `http://` or `https://`
- **Line endings:** Unix (LF) or Windows (CRLF) both acceptable

#### Parsing Algorithm

```python
def parse_feed_list(filepath):
    feeds = []
    with open(filepath, 'r', encoding='utf-8') as f:
        for line in f:
            url = line.strip()
            if url and (url.startswith('http://') or url.startswith('https://')):
                feeds.append(url)
    return feeds
```

---

## File Structure

### Repository Layout

```
feedsForJournalists/
├── .git/                        # Git version control directory
│   └── [Git internal files]
├── LICENSE                      # MIT License (1,067 bytes)
├── readme.md                    # Project documentation (3,216 bytes)
├── list.txt                     # Plain text feed list (5,977 bytes)
├── list.opml                    # OPML feed list (13,963 bytes)
├── claude.md                    # Comprehensive analysis (new)
└── docs/                        # Documentation folder (new)
    ├── INDEX.md                 # Documentation index
    ├── ARCHITECTURE.md          # This file
    ├── USAGE.md                 # User guide
    ├── CONTRIBUTING.md          # Contribution guide
    ├── COMMAND_REFERENCE.md     # Command examples
    └── ARTIKEL_DEUTSCH.md       # German article
```

### File Relationships

```
list.txt (SOURCE OF TRUTH)
    ↓
    ↓ (manual or automated export)
    ↓
list.opml (GENERATED/SYNCHRONIZED)
    ↓
    ↓ (imported by)
    ↓
RSS Readers (Feedly, Inoreader, etc.)
```

**Key Insight:** `list.txt` appears to be the canonical source, with `list.opml` maintained in parallel or generated from it.

---

## Data Flow

### System Architecture Diagram

```
┌─────────────────────────────────────────┐
│         CONTRIBUTION LAYER              │
│  ┌────────────┐    ┌─────────────────┐ │
│  │  GitHub    │    │  Pull Requests  │ │
│  │  Issue #3  │    │  (Direct Edit)  │ │
│  └──────┬─────┘    └────────┬────────┘ │
└─────────┼──────────────────┼───────────┘
          │                  │
          ▼                  ▼
┌─────────────────────────────────────────┐
│         CURATION LAYER                  │
│  ┌─────────────────────────────────┐   │
│  │  Maintainer (Dave Winer)        │   │
│  │  - Reviews suggestions          │   │
│  │  - Validates feed quality       │   │
│  │  - Updates list files           │   │
│  └─────────────┬───────────────────┘   │
└────────────────┼───────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│         DATA LAYER                      │
│  ┌──────────────┐  ┌─────────────────┐ │
│  │  list.txt    │  │   list.opml     │ │
│  │  (Primary)   │  │   (Export)      │ │
│  └──────┬───────┘  └────────┬────────┘ │
└─────────┼──────────────────┼───────────┘
          │                  │
          ▼                  ▼
┌─────────────────────────────────────────┐
│         VERSION CONTROL LAYER           │
│  ┌─────────────────────────────────┐   │
│  │  Git Repository                 │   │
│  │  - Commit: "OPML updated"       │   │
│  │  - Push to GitHub               │   │
│  └─────────────┬───────────────────┘   │
└────────────────┼───────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│         DISTRIBUTION LAYER              │
│  ┌──────────────────┐  ┌─────────────┐ │
│  │  GitHub Pages    │  │  Raw URLs   │ │
│  │  (Web view)      │  │  (Direct)   │ │
│  └────────┬─────────┘  └──────┬──────┘ │
└───────────┼────────────────────┼────────┘
            │                    │
            ▼                    ▼
┌─────────────────────────────────────────┐
│         CONSUMPTION LAYER               │
│  ┌──────────┐  ┌──────────┐  ┌───────┐ │
│  │   RSS    │  │  River5  │  │ APIs  │ │
│  │  Readers │  │  (News   │  │ &     │ │
│  │          │  │  Stream) │  │ Tools │ │
│  └──────────┘  └──────────┘  └───────┘ │
└─────────────────────────────────────────┘
```

### Request Flow Examples

#### Example 1: User Imports OPML

```
1. User downloads list.opml from GitHub
2. User opens RSS reader (e.g., Feedly)
3. User selects "Import OPML" function
4. RSS reader parses OPML file
5. RSS reader extracts all <outline> elements
6. For each feed:
   a. Subscribe to feed URL (xmlUrl attribute)
   b. Set display name (text attribute)
7. User now subscribed to 130+ feeds
```

#### Example 2: Developer Fetches Feed List Programmatically

```
1. Script fetches list.txt via HTTP:
   curl https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt

2. Script parses line by line:
   feeds = text.split('\n')

3. Script subscribes to each feed:
   for feed_url in feeds:
       subscribe_to_feed(feed_url)

4. Aggregator collects articles from all feeds
5. Display in custom interface
```

---

## Update Workflow

### Contribution Process

```
┌─────────────────────────────────────────────────┐
│  STEP 1: Community Suggestion                   │
│  ┌────────────────────────────────────────┐    │
│  │ Contributor posts in GitHub Issue #3   │    │
│  │ "Suggest adding: https://example.com"  │    │
│  └────────────────────────────────────────┘    │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  STEP 2: Community Discussion (Optional)        │
│  ┌────────────────────────────────────────┐    │
│  │ Others comment on feed quality         │    │
│  │ Discussion of relevance and value      │    │
│  └────────────────────────────────────────┘    │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  STEP 3: Maintainer Review                      │
│  ┌────────────────────────────────────────┐    │
│  │ Dave Winer evaluates:                  │    │
│  │ - Feed quality and reliability         │    │
│  │ - Journalistic value                   │    │
│  │ - Redundancy with existing feeds       │    │
│  │ - Technical validity (RSS/Atom)        │    │
│  └────────────────────────────────────────┘    │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  STEP 4: File Updates                           │
│  ┌────────────────────────────────────────┐    │
│  │ Add URL to list.txt                    │    │
│  │ Add <outline> entry to list.opml       │    │
│  │ Maintain alphabetical or topical order │    │
│  └────────────────────────────────────────┘    │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  STEP 5: Git Commit                             │
│  ┌────────────────────────────────────────┐    │
│  │ git add list.txt list.opml             │    │
│  │ git commit -m "OPML updated"           │    │
│  └────────────────────────────────────────┘    │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  STEP 6: Push to GitHub                         │
│  ┌────────────────────────────────────────┐    │
│  │ git push origin main                   │    │
│  │ Files now available to all users       │    │
│  └────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

### Maintenance Operations

**Regular Tasks:**
1. **Feed Validation:** Check that feeds are still active and returning content
2. **Dead Feed Removal:** Remove feeds that have been discontinued or broken
3. **Duplicate Detection:** Ensure no duplicate URLs
4. **Quality Assessment:** Remove feeds that have degraded in quality

**Maintenance Frequency:**
Based on git log, updates occur regularly with "OPML updated" commits, suggesting active ongoing curation.

---

## Integration Patterns

### Pattern 1: Direct OPML Import

**Use Case:** End-user subscribing to feeds in RSS reader

```
User Interface
    ↓
Download list.opml
    ↓
RSS Reader Import Function
    ↓
Parse OPML XML
    ↓
Subscribe to all feeds
```

**Supported Readers:**
- Feedly, Inoreader, The Old Reader, NetNewsWire, Thunderbird, Outlook, and any OPML-compatible reader

### Pattern 2: Programmatic Feed Aggregation

**Use Case:** Building custom news aggregator (like River5)

```javascript
// Node.js example
const fetch = require('node-fetch');

async function fetchFeedList() {
  const url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt';
  const response = await fetch(url);
  const text = await response.text();
  const feeds = text.split('\n').filter(line => line.trim());
  return feeds;
}

async function aggregateFeeds() {
  const feedUrls = await fetchFeedList();
  const Parser = require('rss-parser');
  const parser = new Parser();

  for (const url of feedUrls) {
    try {
      const feed = await parser.parseURL(url);
      console.log(feed.title);
      feed.items.forEach(item => {
        console.log(item.title + ' - ' + item.link);
      });
    } catch (err) {
      console.error(`Error parsing ${url}:`, err.message);
    }
  }
}

aggregateFeeds();
```

### Pattern 3: Feed Analysis and Research

**Use Case:** Academic research on news sources

```python
# Python example
import requests
import feedparser
from collections import Counter

def analyze_feeds():
    # Fetch feed list
    url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt'
    response = requests.get(url)
    feed_urls = response.text.strip().split('\n')

    # Analyze domains
    domains = Counter()
    for feed_url in feed_urls:
        domain = feed_url.split('/')[2]  # Extract domain
        domains[domain] += 1

    # Report
    print(f"Total feeds: {len(feed_urls)}")
    print(f"Unique domains: {len(domains)}")
    print("\nTop 10 domains:")
    for domain, count in domains.most_common(10):
        print(f"  {domain}: {count} feeds")

analyze_feeds()
```

### Pattern 4: Continuous Monitoring

**Use Case:** Stay updated with latest feed additions

```bash
#!/bin/bash
# Monitor for changes to feed list

REPO_URL="https://api.github.com/repos/scripting/feedsForJournalists/commits"
LAST_COMMIT_FILE=".last_commit"

# Get latest commit hash
LATEST_COMMIT=$(curl -s "$REPO_URL" | jq -r '.[0].sha')

if [ -f "$LAST_COMMIT_FILE" ]; then
    LAST_KNOWN=$(cat "$LAST_COMMIT_FILE")
    if [ "$LATEST_COMMIT" != "$LAST_KNOWN" ]; then
        echo "New update detected!"
        # Re-import feeds
        curl -o list.opml https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml
        # Trigger re-import in RSS reader or aggregator
    fi
fi

echo "$LATEST_COMMIT" > "$LAST_COMMIT_FILE"
```

---

## Quality Assurance

### Feed Selection Criteria

From the project's stated philosophy:

1. **Informational Value:** Feed must provide valuable information for informed readers
2. **Reliability:** Source must be dependable and consistently updated
3. **Journalistic Merit:** Content should meet professional journalism standards
4. **No Editorial Requirement:** Inclusion doesn't imply agreement with viewpoint
5. **Diversity:** Represents multiple perspectives and specialties

### Technical Validation

**Feed URL Requirements:**
- Must return valid RSS or Atom XML
- Must use HTTP or HTTPS protocol
- Should return 200 OK status code
- Should update regularly (not stale)

**OPML Validation:**
- Must be well-formed XML
- Must conform to OPML 2.0 specification
- All URLs must be accessible
- Display names should be descriptive

### Validation Script Example

```python
import feedparser
import requests
from xml.etree import ElementTree as ET

def validate_feed_list(opml_path):
    tree = ET.parse(opml_path)
    root = tree.getroot()

    results = {
        'valid': [],
        'invalid': [],
        'unreachable': []
    }

    for outline in root.findall('.//outline'):
        feed_url = outline.get('xmlUrl')
        feed_name = outline.get('text')

        try:
            # Check HTTP accessibility
            response = requests.head(feed_url, timeout=10)
            if response.status_code == 200:
                # Parse feed
                feed = feedparser.parse(feed_url)
                if feed.bozo == 0:  # Valid feed
                    results['valid'].append((feed_name, feed_url))
                else:
                    results['invalid'].append((feed_name, feed_url, feed.bozo_exception))
            else:
                results['unreachable'].append((feed_name, feed_url, response.status_code))
        except Exception as e:
            results['unreachable'].append((feed_name, feed_url, str(e)))

    # Report
    print(f"Valid feeds: {len(results['valid'])}")
    print(f"Invalid feeds: {len(results['invalid'])}")
    print(f"Unreachable feeds: {len(results['unreachable'])}")

    return results

# Run validation
validate_feed_list('list.opml')
```

---

## Performance Considerations

### Scalability

**Current Scale:**
- 130+ feeds
- ~14KB OPML file
- ~6KB text file

**Theoretical Limits:**
- OPML: Can handle thousands of feeds (XML parsing limit ~10MB practical)
- Plain text: Limited only by memory (can handle millions of URLs)
- GitHub: No size limit concerns for text files under 100MB

**Performance Impact:**
- Import time in RSS reader: 1-5 minutes for 130 feeds
- Parsing time: <1 second for both formats
- Network transfer: Negligible (<50KB total)

### Caching Strategy

For programmatic users:

```python
import requests
import time
from pathlib import Path

CACHE_FILE = 'feed_list_cache.txt'
CACHE_DURATION = 86400  # 24 hours

def get_feed_list():
    # Check cache
    if Path(CACHE_FILE).exists():
        cache_age = time.time() - Path(CACHE_FILE).stat().st_mtime
        if cache_age < CACHE_DURATION:
            with open(CACHE_FILE) as f:
                return f.read().splitlines()

    # Fetch fresh copy
    url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt'
    response = requests.get(url)
    feeds = response.text.splitlines()

    # Update cache
    with open(CACHE_FILE, 'w') as f:
        f.write(response.text)

    return feeds
```

---

## Security Considerations

### Trust Model

**Repository Security:**
- Hosted on GitHub (trusted platform)
- Maintained by Dave Winer (established reputation)
- Public repository (transparent changes)
- Git history provides audit trail

**Feed URL Security:**
- Mix of HTTP and HTTPS URLs
- No validation of feed content (user's RSS reader handles this)
- No authentication required
- Public feeds only (no private/authenticated feeds)

### Potential Risks

1. **Malicious Feed Injection:**
   - **Risk:** Compromised maintainer account could add malicious feeds
   - **Mitigation:** Git history allows rollback; community review

2. **Feed Content Risks:**
   - **Risk:** Feed could be compromised to serve malware or phishing links
   - **Mitigation:** RSS readers typically sandbox content; user discretion

3. **Privacy Considerations:**
   - **Risk:** Subscribing to feeds may reveal interests to feed providers
   - **Mitigation:** Use RSS reader with privacy features; VPN

### Best Practices for Users

1. Review feeds before subscribing (don't blindly import all)
2. Use RSS reader with security features (content sanitization)
3. Keep RSS reader software updated
4. Monitor feeds for suspicious content
5. Unsubscribe from low-quality or compromised feeds

---

## Future Architecture Considerations

### Potential Enhancements

1. **Categorization:**
   - Add category tags to OPML (nested outlines)
   - Create category-specific OPML files

2. **Metadata Enrichment:**
   - Add feed descriptions
   - Include publication frequency
   - Tag with topics/regions

3. **JSON Format:**
   - Offer JSON Feed List format for modern APIs
   - Structure: `{"feeds": [{"url": "...", "title": "...", "category": "..."}]}`

4. **Automated Validation:**
   - GitHub Actions to validate feed accessibility
   - Automated removal of dead feeds
   - Pull request checks for new feed suggestions

5. **API Wrapper:**
   - Simple REST API to query feed list
   - Filter by category, region, or other criteria
   - Track usage statistics

### Maintaining Simplicity

Any enhancements should preserve core architectural principles:
- Keep plain text format as canonical source
- Maintain OPML compatibility
- No required dependencies or build process
- Human-readable and human-editable files

---

## Conclusion

The feedsForJournalists architecture demonstrates that **simplicity can be a feature, not a limitation**. By avoiding code in favor of curated data, using established standards rather than custom formats, and prioritizing accessibility over sophistication, the project achieves:

- **Universal compatibility**
- **Zero maintenance burden**
- **Decades-long viability**
- **Maximum accessibility**

This architecture serves as a model for data-centric open source projects that prioritize longevity and usability over technical complexity.

---

**Document Version:** 1.0
**Last Updated:** November 16, 2025
**Maintained By:** feedsForJournalists documentation project
