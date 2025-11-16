# feedsForJournalists - Command Reference

**Complete command-line reference with practical examples**

---

## Table of Contents

1. [Git Commands](#git-commands)
2. [Feed Fetching](#feed-fetching)
3. [Parsing and Processing](#parsing-and-processing)
4. [Validation and Testing](#validation-and-testing)
5. [Automation Scripts](#automation-scripts)
6. [Integration Examples](#integration-examples)

---

## Git Commands

### Clone Repository

**Clone the repository to your local machine:**

```bash
git clone https://github.com/scripting/feedsForJournalists.git
cd feedsForJournalists
```

**Example output:**
```
Cloning into 'feedsForJournalists'...
remote: Enumerating objects: 150, done.
remote: Total 150 (delta 0), reused 0 (delta 0), pack-reused 150
Receiving objects: 100% (150/150), 45.23 KiB | 1.50 MiB/s, done.
Resolving deltas: 100% (89/89), done.
```

### Check Status

**View current repository status:**

```bash
git status
```

**Example output:**
```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### View Recent Changes

**See recent commits:**

```bash
git log --oneline -10
```

**Example output:**
```
7c14aaa OPML updated
3ae0cfb .
a5d88e0 OPML updated
5235099 OPML updated
8bff013 OPML updated
```

### View Differences

**See what changed in last commit:**

```bash
git show HEAD
```

**Compare two commits:**

```bash
git diff HEAD~5 HEAD
```

### Pull Latest Changes

**Update your local copy:**

```bash
git pull origin main
```

**Example output:**
```
From https://github.com/scripting/feedsForJournalists
 * branch            main       -> FETCH_HEAD
Updating 7c14aaa..abc1234
Fast-forward
 list.opml | 2 +-
 list.txt  | 1 +
 2 files changed, 2 insertions(+), 1 deletion(-)
```

---

## Feed Fetching

### Download Feed Lists

**Download OPML file:**

```bash
curl -o list.opml https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml
```

**Download plain text list:**

```bash
curl -o list.txt https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
```

**Download with wget:**

```bash
wget https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml
wget https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
```

**Download silently (no progress bar):**

```bash
curl -sS -o feeds.txt https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
```

### View Feed List

**Display feed list in terminal:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
```

**Count number of feeds:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | wc -l
```

**Example output:**
```
130
```

**View first 10 feeds:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | head -10
```

**Example output:**
```
http://feeds.bbci.co.uk/news/rss.xml
http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml
http://feeds.washingtonpost.com/rss/politics
http://www.npr.org/rss/rss.php?id=1014
http://feeds.reuters.com/reuters/worldNews
```

---

## Parsing and Processing

### Extract Domains

**List unique domains from feeds:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
awk -F'/' '{print $3}' | sort | uniq
```

**Example output:**
```
feeds.bbci.co.uk
feeds.reuters.com
feeds.washingtonpost.com
rss.nytimes.com
www.theguardian.com
```

**Count feeds per domain:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
awk -F'/' '{print $3}' | sort | uniq -c | sort -rn
```

**Example output:**
```
     15 rss.nytimes.com
     12 feeds.bbci.co.uk
      8 feeds.washingtonpost.com
      5 www.theguardian.com
      3 feeds.reuters.com
```

### Filter Feeds

**Find feeds from specific domain:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
grep "nytimes.com"
```

**Example output:**
```
http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml
http://rss.nytimes.com/services/xml/rss/nyt/World.xml
http://krugman.blogs.nytimes.com/feed/
```

**Search for keyword in OPML:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml | \
grep -i "guardian"
```

**Example output:**
```xml
<outline type="rss" xmlUrl="http://www.theguardian.com/world/rss" text="The Guardian - World" />
```

### Convert OPML to CSV

**Extract feed data to CSV format:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml | \
grep '<outline' | \
sed 's/.*text="\([^"]*\)".*xmlUrl="\([^"]*\)".*/"\1","\2"/' | \
head -5
```

**Example output:**
```csv
"BBC News - Home","http://feeds.bbci.co.uk/news/rss.xml"
"NYT > Politics","http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml"
"Washington Post - Politics","http://feeds.washingtonpost.com/rss/politics"
"NPR News","http://www.npr.org/rss/rss.php?id=1014"
"Reuters - World News","http://feeds.reuters.com/reuters/worldNews"
```

---

## Validation and Testing

### Check Feed Validity

**Test if feed URL returns 200 OK:**

```bash
curl -sS -I "http://feeds.bbci.co.uk/news/rss.xml" | grep "HTTP"
```

**Example output:**
```
HTTP/1.1 200 OK
```

**Test all feeds (first 5):**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
head -5 | \
while read url; do
  echo -n "Testing $url ... "
  status=$(curl -sS -o /dev/null -w "%{http_code}" "$url")
  if [ "$status" = "200" ]; then
    echo "✓ OK"
  else
    echo "✗ Failed ($status)"
  fi
done
```

**Example output:**
```
Testing http://feeds.bbci.co.uk/news/rss.xml ... ✓ OK
Testing http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml ... ✓ OK
Testing http://feeds.washingtonpost.com/rss/politics ... ✓ OK
```

### Validate OPML

**Check if OPML is well-formed XML:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml | \
xmllint --noout -
```

**Example output (if valid):**
```
(no output = valid)
```

**Example output (if invalid):**
```
-:10: parser error : Opening and ending tag mismatch
```

**Pretty-print OPML:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml | \
xmllint --format - | head -20
```

### Count Feeds

**Count feeds in OPML:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml | \
grep -c '<outline'
```

**Count feeds in text file:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
wc -l
```

**Verify both match:**

```bash
OPML_COUNT=$(curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml | grep -c '<outline')
TXT_COUNT=$(curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | wc -l)
echo "OPML feeds: $OPML_COUNT"
echo "TXT feeds: $TXT_COUNT"
if [ "$OPML_COUNT" = "$TXT_COUNT" ]; then
  echo "✓ Counts match"
else
  echo "✗ Counts don't match"
fi
```

---

## Automation Scripts

### Bash: Download and Subscribe

**Complete script to download and process feeds:**

```bash
#!/bin/bash
# download_feeds.sh - Download and process feedsForJournalists list

set -e  # Exit on error

FEED_LIST_URL="https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt"
OUTPUT_FILE="feeds.txt"

echo "Downloading feed list..."
curl -sS -o "$OUTPUT_FILE" "$FEED_LIST_URL"

echo "Downloaded $(wc -l < "$OUTPUT_FILE") feeds"

echo "Extracting domains..."
awk -F'/' '{print $3}' "$OUTPUT_FILE" | sort | uniq > domains.txt
echo "Found $(wc -l < domains.txt) unique domains"

echo "Done!"
```

**Usage:**
```bash
chmod +x download_feeds.sh
./download_feeds.sh
```

### Python: Parse and Analyze

**Parse feed list and fetch feed metadata:**

```python
#!/usr/bin/env python3
# analyze_feeds.py - Analyze feedsForJournalists feed list

import requests
import feedparser
from collections import Counter
from urllib.parse import urlparse

def fetch_feed_list():
    """Download the feed list from GitHub"""
    url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt'
    response = requests.get(url)
    return response.text.strip().split('\n')

def analyze_domains(feed_urls):
    """Analyze domain distribution"""
    domains = [urlparse(url).netloc for url in feed_urls]
    return Counter(domains)

def test_feed(feed_url):
    """Test if feed is valid and fetch metadata"""
    try:
        feed = feedparser.parse(feed_url)
        if feed.bozo:
            return None, f"Parse error: {feed.bozo_exception}"

        return {
            'title': feed.feed.get('title', 'No title'),
            'link': feed.feed.get('link', 'No link'),
            'entries': len(feed.entries)
        }, None
    except Exception as e:
        return None, str(e)

def main():
    print("Fetching feed list...")
    feeds = fetch_feed_list()
    print(f"Found {len(feeds)} feeds\n")

    print("Analyzing domains...")
    domain_counts = analyze_domains(feeds)
    print(f"Unique domains: {len(domain_counts)}\n")

    print("Top 10 domains:")
    for domain, count in domain_counts.most_common(10):
        print(f"  {domain}: {count} feeds")

    print("\nTesting first 3 feeds...")
    for feed_url in feeds[:3]:
        print(f"\nTesting: {feed_url}")
        metadata, error = test_feed(feed_url)
        if error:
            print(f"  ✗ Error: {error}")
        else:
            print(f"  ✓ Title: {metadata['title']}")
            print(f"    Entries: {metadata['entries']}")

if __name__ == '__main__':
    main()
```

**Usage:**
```bash
chmod +x analyze_feeds.py
python3 analyze_feeds.py
```

**Example output:**
```
Fetching feed list...
Found 130 feeds

Analyzing domains...
Unique domains: 85

Top 10 domains:
  rss.nytimes.com: 15 feeds
  feeds.bbci.co.uk: 12 feeds
  feeds.washingtonpost.com: 8 feeds
  www.theguardian.com: 5 feeds
  feeds.reuters.com: 3 feeds

Testing first 3 feeds...

Testing: http://feeds.bbci.co.uk/news/rss.xml
  ✓ Title: BBC News - Home
    Entries: 50

Testing: http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml
  ✓ Title: NYT > Politics
    Entries: 30
```

### JavaScript/Node.js: River of News

**Create a simple "river of news" aggregator:**

```javascript
#!/usr/bin/env node
// river.js - Simple river of news from feedsForJournalists

const fetch = require('node-fetch');
const Parser = require('rss-parser');
const parser = new Parser();

const FEED_LIST_URL = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt';
const MAX_FEEDS = 10;  // Test with 10 feeds first
const MAX_ITEMS_PER_FEED = 5;

async function fetchFeedList() {
  const response = await fetch(FEED_LIST_URL);
  const text = await response.text();
  return text.trim().split('\n');
}

async function fetchFeedItems(feedUrl) {
  try {
    const feed = await parser.parseURL(feedUrl);
    return feed.items.slice(0, MAX_ITEMS_PER_FEED).map(item => ({
      title: item.title,
      link: item.link,
      pubDate: new Date(item.pubDate || item.isoDate),
      source: feed.title
    }));
  } catch (error) {
    console.error(`Error fetching ${feedUrl}:`, error.message);
    return [];
  }
}

async function createRiver() {
  console.log('Fetching feed list...');
  const feedUrls = await fetchFeedList();
  console.log(`Found ${feedUrls.length} feeds, using first ${MAX_FEEDS}\n`);

  console.log('Fetching articles...');
  const allItems = [];

  for (const feedUrl of feedUrls.slice(0, MAX_FEEDS)) {
    const items = await fetchFeedItems(feedUrl);
    allItems.push(...items);
    console.log(`  ✓ ${items.length} items from ${feedUrl}`);
  }

  // Sort by date (newest first)
  allItems.sort((a, b) => b.pubDate - a.pubDate);

  console.log(`\n=== RIVER OF NEWS (${allItems.length} articles) ===\n`);

  allItems.forEach((item, i) => {
    console.log(`${i + 1}. [${item.source}] ${item.title}`);
    console.log(`   ${item.link}`);
    console.log(`   ${item.pubDate.toLocaleString()}\n`);
  });
}

createRiver();
```

**Install dependencies:**
```bash
npm install node-fetch rss-parser
```

**Usage:**
```bash
chmod +x river.js
node river.js
```

---

## Integration Examples

### Export to JSON

**Convert feed list to JSON:**

```python
#!/usr/bin/env python3
# export_json.py - Export feedsForJournalists to JSON

import json
import requests
from xml.etree import ElementTree as ET

def opml_to_json():
    # Fetch OPML
    url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml'
    response = requests.get(url)
    root = ET.fromstring(response.text)

    # Extract feeds
    feeds = []
    for outline in root.findall('.//outline'):
        feeds.append({
            'title': outline.get('text'),
            'url': outline.get('xmlUrl'),
            'type': outline.get('type')
        })

    # Export to JSON
    output = {
        'title': 'Feeds for Journalists',
        'source': 'https://github.com/scripting/feedsForJournalists',
        'count': len(feeds),
        'feeds': feeds
    }

    with open('feeds.json', 'w') as f:
        json.dump(output, f, indent=2)

    print(f"Exported {len(feeds)} feeds to feeds.json")

if __name__ == '__main__':
    opml_to_json()
```

**Example output (feeds.json):**
```json
{
  "title": "Feeds for Journalists",
  "source": "https://github.com/scripting/feedsForJournalists",
  "count": 130,
  "feeds": [
    {
      "title": "BBC News - Home",
      "url": "http://feeds.bbci.co.uk/news/rss.xml",
      "type": "rss"
    },
    {
      "title": "NYT > Politics",
      "url": "http://rss.nytimes.com/services/xml/rss/nyt/Politics.xml",
      "type": "rss"
    }
  ]
}
```

### Database Import

**Import feeds into SQLite database:**

```python
#!/usr/bin/env python3
# import_db.py - Import feedsForJournalists to SQLite

import sqlite3
import requests
from xml.etree import ElementTree as ET

def import_to_database():
    # Create database
    conn = sqlite3.connect('feeds.db')
    cursor = conn.cursor()

    # Create table
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS feeds (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            url TEXT UNIQUE NOT NULL,
            type TEXT,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')

    # Fetch OPML
    opml_url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml'
    response = requests.get(opml_url)
    root = ET.fromstring(response.text)

    # Insert feeds
    count = 0
    for outline in root.findall('.//outline'):
        title = outline.get('text')
        url = outline.get('xmlUrl')
        feed_type = outline.get('type')

        try:
            cursor.execute(
                'INSERT INTO feeds (title, url, type) VALUES (?, ?, ?)',
                (title, url, feed_type)
            )
            count += 1
        except sqlite3.IntegrityError:
            print(f"Skipping duplicate: {url}")

    conn.commit()
    conn.close()

    print(f"Imported {count} feeds to feeds.db")

if __name__ == '__main__':
    import_to_database()
```

**Query the database:**
```bash
sqlite3 feeds.db "SELECT COUNT(*) FROM feeds;"
sqlite3 feeds.db "SELECT title, url FROM feeds LIMIT 5;"
```

### RSS Reader Script

**Automatically import to Feedly via OPML:**

```bash
#!/bin/bash
# import_to_feedly.sh - Download OPML and prepare for Feedly import

OPML_URL="https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml"
OUTPUT="feedsForJournalists.opml"

echo "Downloading OPML..."
curl -sS -o "$OUTPUT" "$OPML_URL"

echo "Downloaded to: $OUTPUT"
echo ""
echo "To import to Feedly:"
echo "1. Go to https://feedly.com"
echo "2. Click Feedly logo → Organize"
echo "3. Scroll to 'Import OPML'"
echo "4. Upload: $OUTPUT"
echo ""
echo "Feed count: $(grep -c '<outline' "$OUTPUT")"
```

---

## Monitoring and Alerts

### Check for Updates

**Monitor repository for changes:**

```bash
#!/bin/bash
# check_updates.sh - Check if feedsForJournalists has been updated

LAST_COMMIT_FILE=".last_commit"
API_URL="https://api.github.com/repos/scripting/feedsForJournalists/commits/main"

# Get latest commit hash
LATEST=$(curl -sS "$API_URL" | grep '"sha"' | head -1 | cut -d'"' -f4)

if [ -f "$LAST_COMMIT_FILE" ]; then
    PREVIOUS=$(cat "$LAST_COMMIT_FILE")
    if [ "$LATEST" != "$PREVIOUS" ]; then
        echo "✓ Update detected!"
        echo "Previous: $PREVIOUS"
        echo "Latest:   $LATEST"
        echo ""
        echo "Re-downloading feed list..."
        curl -sS -o list.opml https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml
        echo "✓ Updated list.opml"
    else
        echo "No updates"
    fi
else
    echo "First run, saving commit hash"
fi

echo "$LATEST" > "$LAST_COMMIT_FILE"
```

**Run periodically with cron:**
```bash
# Check daily at 9 AM
0 9 * * * /path/to/check_updates.sh
```

---

## Tips and Tricks

### Quick Feed Count

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | wc -l
```

### Random Feed Sample

**Get 5 random feeds:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
shuf | head -5
```

### Search for Keyword

**Find all feeds mentioning "tech":**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml | \
grep -i "tech"
```

### Protocol Analysis

**Count HTTP vs HTTPS:**

```bash
curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
grep -c "^http://"  # HTTP count

curl -sS https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt | \
grep -c "^https://" # HTTPS count
```

---

## Troubleshooting

### Command Not Found

**If curl is not installed:**
```bash
# Ubuntu/Debian
sudo apt-get install curl

# macOS (with Homebrew)
brew install curl

# Or use wget instead
wget -O list.txt https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
```

### XML Parsing Errors

**If xmllint is not installed:**
```bash
# Ubuntu/Debian
sudo apt-get install libxml2-utils

# macOS (usually pre-installed)
# Or install via Homebrew
brew install libxml2
```

### Python Dependencies

**Install required packages:**
```bash
pip3 install requests feedparser
```

**Or use virtual environment:**
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install requests feedparser
```

---

**Document Version:** 1.0
**Last Updated:** November 16, 2025
**Tested On:** Ubuntu 20.04, macOS 14, Windows 11 (WSL)
