# Command Reference

Complete reference for working with feedsForJournalists feed lists, including usage examples for various tools and scenarios.

---

## Table of Contents

1. [Basic Operations](#basic-operations)
2. [RSS Reader Import](#rss-reader-import)
3. [River5 Integration](#river5-integration)
4. [Command Line Tools](#command-line-tools)
5. [Scripting Examples](#scripting-examples)
6. [Validation & Maintenance](#validation--maintenance)
7. [Converting Formats](#converting-formats)
8. [Advanced Usage](#advanced-usage)

---

## Basic Operations

### Download the Feed Lists

**Clone the entire repository:**
```bash
git clone https://github.com/scripting/feedsForJournalists.git
cd feedsForJournalists
```

**Download OPML file only:**
```bash
wget https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml
# or
curl -O https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml
```

**Download plain text list only:**
```bash
wget https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
# or
curl -O https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
```

### View Feed Lists

**Display all feeds in terminal:**
```bash
cat list.txt
```

**Count total feeds:**
```bash
wc -l list.txt
# Output: 130 list.txt
```

**Search for specific feeds:**
```bash
grep -i "nytimes" list.txt
grep -i "bbc" list.txt
grep -i "politics" list.opml
```

**View first 10 feeds:**
```bash
head -10 list.txt
```

**View last 10 feeds:**
```bash
tail -10 list.txt
```

---

## RSS Reader Import

### Feedly

**Import via OPML:**
1. Log in to Feedly
2. Click your profile icon (top right)
3. Select "Organize" or "Import OPML"
4. Click "Import OPML"
5. Select `list.opml` file
6. Click "Import"
7. All 129 feeds will be added to your Feedly

**Manual import via URL:**
```bash
# Copy any URL from list.txt
# In Feedly: Click "+ Add Content" and paste URL
```

### NewsBlur

**Import OPML:**
1. Open NewsBlur
2. Click gear icon (Settings)
3. Select "Import & Export"
4. Click "Import from Google Reader or OPML"
5. Choose `list.opml`
6. Click "Import"

### Thunderbird

**Import OPML to Thunderbird RSS:**
1. Open Thunderbird
2. Go to Tools > Import
3. Select "Import feeds (OPML)" (may need to enable RSS account first)
4. Browse to `list.opml`
5. Click Open

**Alternative - Manual setup:**
```bash
# Copy Thunderbird feeds.json format
# Location: ~/.thunderbird/[profile]/Mail/Feeds/
```

### Tiny Tiny RSS (TT-RSS)

**Import OPML:**
```bash
# Via web interface:
# 1. Go to Preferences > Feeds
# 2. Click "Import OPML"
# 3. Select list.opml
# 4. Click Import

# Via command line:
./update.php --opml-import /path/to/list.opml
```

### Vienna RSS

**Import for Mac users:**
1. Open Vienna
2. File > Import Subscriptions
3. Select `list.opml`
4. Click Import

### Inoreader

**Import OPML:**
1. Click Preferences (gear icon)
2. Select "Import/Export"
3. Click "Import subscriptions (OPML)"
4. Choose `list.opml`
5. Click Upload

---

## River5 Integration

### Install River5

**Clone and setup River5:**
```bash
# Clone River5
git clone https://github.com/scripting/river5.git
cd river5

# Install dependencies
npm install

# Start River5
node river5.js
```

### Add feedsForJournalists List

**Method 1: Copy OPML to River5:**
```bash
# Copy list to River5 lists directory
cp /path/to/feedsForJournalists/list.opml ~/river5/lists/journalists.opml

# River5 will automatically detect and aggregate feeds
```

**Method 2: Configure River5:**
```bash
# Edit River5 config.json
nano ~/river5/config.json

# Add OPML file path to lists array:
{
  "lists": [
    "lists/journalists.opml"
  ]
}

# Restart River5
node river5.js
```

### View River5 Output

**Access the river:**
```bash
# Open in browser:
http://localhost:1337/

# Or specific river:
http://localhost:1337/river/journalists
```

**Export river as JSON:**
```bash
curl http://localhost:1337/river/journalists.json > river-output.json
```

---

## Command Line Tools

### Using `curl` to Test Feeds

**Test single feed:**
```bash
# Fetch a feed and display
curl "http://www.nytimes.com/services/xml/rss/nyt/Politics.xml"

# Test feed is accessible (HTTP status)
curl -I "http://www.nytimes.com/services/xml/rss/nyt/Politics.xml"
```

**Test all feeds:**
```bash
# Check HTTP status of all feeds
while IFS= read -r url; do
    [ -z "$url" ] && continue  # Skip empty lines
    echo "Testing: $url"
    curl -I -s "$url" | head -1
done < list.txt
```

### Using `xmllint` to Validate OPML

**Validate OPML format:**
```bash
xmllint --noout list.opml
# No output = valid XML

# Pretty print OPML
xmllint --format list.opml

# Validate against OPML schema
xmllint --noout --schema opml.xsd list.opml
```

### Using `grep` to Search Feeds

**Find feeds by keyword:**
```bash
# Case-insensitive search in OPML
grep -i "technology" list.opml

# Search for specific domains
grep "nytimes.com" list.txt

# Count feeds from specific source
grep -c "washingtonpost.com" list.txt
```

**Extract feed titles from OPML:**
```bash
grep 'text=' list.opml | sed 's/.*text="\([^"]*\)".*/\1/'
```

**Extract only feed URLs from OPML:**
```bash
grep 'xmlUrl=' list.opml | sed 's/.*xmlUrl="\([^"]*\)".*/\1/'
```

### Using `awk` for Processing

**Extract and format feed info:**
```bash
# Extract domains from URLs
awk -F/ '{print $3}' list.txt | sort | uniq

# Count feeds per domain
awk -F/ '{print $3}' list.txt | sort | uniq -c | sort -rn

# Print numbered list of feeds
awk '{print NR". "$0}' list.txt
```

---

## Scripting Examples

### Bash: Validate All Feeds

**Check if feeds are accessible:**
```bash
#!/bin/bash
# validate-feeds.sh

input_file="list.txt"
output_file="validation-report.txt"

echo "Feed Validation Report - $(date)" > "$output_file"
echo "========================================" >> "$output_file"

while IFS= read -r feed_url; do
    [ -z "$feed_url" ] && continue

    echo "Testing: $feed_url"

    http_code=$(curl -s -o /dev/null -w "%{http_code}" "$feed_url")

    if [ "$http_code" -eq 200 ]; then
        echo "✓ OK: $feed_url (HTTP $http_code)" >> "$output_file"
    else
        echo "✗ FAIL: $feed_url (HTTP $http_code)" >> "$output_file"
    fi

    sleep 1  # Be nice to servers
done < "$input_file"

echo "Validation complete. Results in $output_file"
```

**Usage:**
```bash
chmod +x validate-feeds.sh
./validate-feeds.sh
cat validation-report.txt
```

### Python: Parse and Analyze Feeds

**Read and process feed list:**
```python
#!/usr/bin/env python3
# analyze-feeds.py

from urllib.parse import urlparse
from collections import Counter

def analyze_feeds(filename):
    """Analyze feed domains and protocols"""
    domains = []
    protocols = []

    with open(filename, 'r') as f:
        for line in f:
            url = line.strip()
            if url:
                parsed = urlparse(url)
                domains.append(parsed.netloc)
                protocols.append(parsed.scheme)

    print(f"Total feeds: {len(domains)}")
    print(f"\nTop 10 domains:")
    for domain, count in Counter(domains).most_common(10):
        print(f"  {domain}: {count}")

    print(f"\nProtocols:")
    for proto, count in Counter(protocols).items():
        print(f"  {proto}: {count}")

if __name__ == '__main__':
    analyze_feeds('list.txt')
```

**Usage:**
```bash
chmod +x analyze-feeds.py
./analyze-feeds.py
```

### Python: Parse OPML with ElementTree

**Extract feed data from OPML:**
```python
#!/usr/bin/env python3
# parse-opml.py

import xml.etree.ElementTree as ET

def parse_opml(filename):
    """Parse OPML and extract feed information"""
    tree = ET.parse(filename)
    root = tree.getroot()

    feeds = []
    for outline in root.findall('.//outline[@type="rss"]'):
        feed = {
            'title': outline.get('text'),
            'url': outline.get('xmlUrl')
        }
        feeds.append(feed)

    print(f"Found {len(feeds)} feeds:\n")
    for i, feed in enumerate(feeds, 1):
        print(f"{i}. {feed['title']}")
        print(f"   {feed['url']}\n")

if __name__ == '__main__':
    parse_opml('list.opml')
```

**Usage:**
```bash
chmod +x parse-opml.py
./parse-opml.py | less
```

### JavaScript/Node.js: Process Feeds

**Read feeds with Node.js:**
```javascript
#!/usr/bin/env node
// process-feeds.js

const fs = require('fs');
const https = require('https');

// Read feed list
const feeds = fs.readFileSync('list.txt', 'utf8')
    .split('\n')
    .filter(line => line.trim());

console.log(`Total feeds: ${feeds.length}\n`);

// Test first feed
const testFeed = feeds[0];
console.log(`Testing: ${testFeed}`);

https.get(testFeed, (res) => {
    console.log(`Status: ${res.statusCode}`);
    console.log(`Content-Type: ${res.headers['content-type']}`);
}).on('error', (err) => {
    console.error(`Error: ${err.message}`);
});
```

**Usage:**
```bash
chmod +x process-feeds.js
./process-feeds.js
```

---

## Validation & Maintenance

### Check for Dead Feeds

**Using `curl` with status codes:**
```bash
#!/bin/bash
# check-dead-feeds.sh

dead_feeds=()

while IFS= read -r url; do
    [ -z "$url" ] && continue

    http_code=$(curl -s -o /dev/null -w "%{http_code}" -L "$url")

    if [ "$http_code" -ne 200 ]; then
        echo "Dead feed: $url (HTTP $http_code)"
        dead_feeds+=("$url")
    fi

    sleep 1
done < list.txt

echo -e "\n========================================="
echo "Total dead feeds: ${#dead_feeds[@]}"
```

### Check for Duplicate Feeds

**Find duplicates in list.txt:**
```bash
sort list.txt | uniq -d
```

**Count unique vs total:**
```bash
total=$(wc -l < list.txt)
unique=$(sort list.txt | uniq | wc -l)
duplicates=$((total - unique))

echo "Total feeds: $total"
echo "Unique feeds: $unique"
echo "Duplicates: $duplicates"
```

### Verify OPML and TXT Sync

**Compare feed counts:**
```bash
txt_count=$(grep -v '^$' list.txt | wc -l)
opml_count=$(grep -c 'type="rss"' list.opml)

echo "Feeds in list.txt: $txt_count"
echo "Feeds in list.opml: $opml_count"

if [ "$txt_count" -eq "$opml_count" ]; then
    echo "✓ Files are in sync"
else
    echo "✗ Files are out of sync!"
fi
```

---

## Converting Formats

### Convert TXT to OPML

**Generate OPML from text file:**
```python
#!/usr/bin/env python3
# txt2opml.py

from datetime import datetime

def txt_to_opml(txt_file, opml_file):
    """Convert plain text feed list to OPML"""

    # Read URLs from text file
    with open(txt_file, 'r') as f:
        urls = [line.strip() for line in f if line.strip()]

    # Generate OPML
    now = datetime.utcnow().strftime('%a, %d %b %Y %H:%M:%S GMT')

    opml = ['<?xml version="1.0" encoding="UTF-8"?>']
    opml.append('<opml version="2.0">')
    opml.append('  <head>')
    opml.append('    <title>Feeds for Journalists list in OPML</title>')
    opml.append('    <link>https://github.com/scripting/feedsForJournalists</link>')
    opml.append(f'    <dateCreated>{now}</dateCreated>')
    opml.append(f'    <dateModified>{now}</dateModified>')
    opml.append('  </head>')
    opml.append('  <body>')

    for url in urls:
        # Extract title from URL (simple approach)
        title = url.split('/')[-1] or url
        opml.append(f'    <outline type="rss" xmlUrl="{url}" text="{title}" />')

    opml.append('  </body>')
    opml.append('</opml>')

    # Write OPML file
    with open(opml_file, 'w') as f:
        f.write('\n'.join(opml))

    print(f"Converted {len(urls)} feeds to OPML")

if __name__ == '__main__':
    txt_to_opml('list.txt', 'output.opml')
```

**Usage:**
```bash
chmod +x txt2opml.py
./txt2opml.py
```

### Convert OPML to TXT

**Extract URLs from OPML:**
```bash
# Using grep and sed
grep 'xmlUrl=' list.opml | sed 's/.*xmlUrl="\([^"]*\)".*/\1/' > output.txt

# Verify
wc -l output.txt
```

**Using Python:**
```python
#!/usr/bin/env python3
# opml2txt.py

import xml.etree.ElementTree as ET

def opml_to_txt(opml_file, txt_file):
    """Convert OPML to plain text feed list"""
    tree = ET.parse(opml_file)
    root = tree.getroot()

    urls = []
    for outline in root.findall('.//outline[@type="rss"]'):
        url = outline.get('xmlUrl')
        if url:
            urls.append(url)

    with open(txt_file, 'w') as f:
        for url in urls:
            f.write(url + '\n')

    print(f"Extracted {len(urls)} URLs to {txt_file}")

if __name__ == '__main__':
    opml_to_txt('list.opml', 'output.txt')
```

---

## Advanced Usage

### Fetch and Parse Feed Content

**Using `feedparser` in Python:**
```python
#!/usr/bin/env python3
# fetch-feeds.py

import feedparser
from datetime import datetime

def fetch_feed(url):
    """Fetch and display feed content"""
    feed = feedparser.parse(url)

    print(f"\nFeed: {feed.feed.get('title', 'Unknown')}")
    print(f"URL: {url}")
    print(f"Updated: {feed.feed.get('updated', 'Unknown')}")
    print(f"Entries: {len(feed.entries)}\n")

    # Display first 5 entries
    for entry in feed.entries[:5]:
        print(f"  • {entry.get('title', 'No title')}")
        print(f"    {entry.get('link', 'No link')}")
        print(f"    {entry.get('published', 'No date')}\n")

if __name__ == '__main__':
    # Test with first feed from list
    with open('list.txt', 'r') as f:
        first_feed = f.readline().strip()

    fetch_feed(first_feed)
```

**Installation and usage:**
```bash
pip install feedparser
chmod +x fetch-feeds.py
./fetch-feeds.py
```

### Aggregate Multiple Feeds

**Combine feeds into single river:**
```python
#!/usr/bin/env python3
# aggregate-feeds.py

import feedparser
import json
from datetime import datetime

def aggregate_feeds(feed_list_file, output_file):
    """Aggregate all feeds into single JSON river"""

    # Read feed list
    with open(feed_list_file, 'r') as f:
        feed_urls = [line.strip() for line in f if line.strip()]

    all_entries = []

    # Fetch each feed
    for url in feed_urls[:10]:  # Limit to first 10 for demo
        print(f"Fetching: {url}")
        try:
            feed = feedparser.parse(url)
            for entry in feed.entries[:5]:  # Top 5 from each
                all_entries.append({
                    'title': entry.get('title', 'No title'),
                    'link': entry.get('link', ''),
                    'published': entry.get('published', ''),
                    'source': feed.feed.get('title', url)
                })
        except Exception as e:
            print(f"Error fetching {url}: {e}")

    # Save as JSON
    with open(output_file, 'w') as f:
        json.dump(all_entries, f, indent=2)

    print(f"\nAggregated {len(all_entries)} entries to {output_file}")

if __name__ == '__main__':
    aggregate_feeds('list.txt', 'river.json')
```

### Filter Feeds by Criteria

**Extract feeds matching criteria:**
```bash
# Get only HTTPS feeds
grep '^https://' list.txt > https-feeds.txt

# Get feeds from specific domain
grep 'nytimes.com' list.txt > nytimes-feeds.txt

# Exclude certain domains
grep -v 'feedburner.com' list.txt > no-feedburner.txt
```

### Create Custom OPML Subsets

**Generate OPML with filtered feeds:**
```python
#!/usr/bin/env python3
# filter-opml.py

import xml.etree.ElementTree as ET
import sys

def filter_opml(input_file, output_file, keyword):
    """Create OPML subset containing only feeds matching keyword"""
    tree = ET.parse(input_file)
    root = tree.getroot()

    # Create new OPML structure
    new_root = ET.Element('opml', version='2.0')
    head = ET.SubElement(new_root, 'head')
    ET.SubElement(head, 'title').text = f'Filtered feeds: {keyword}'

    body = ET.SubElement(new_root, 'body')

    # Copy matching feeds
    count = 0
    for outline in root.findall('.//outline[@type="rss"]'):
        text = outline.get('text', '').lower()
        url = outline.get('xmlUrl', '').lower()

        if keyword.lower() in text or keyword.lower() in url:
            body.append(outline)
            count += 1

    # Save filtered OPML
    tree = ET.ElementTree(new_root)
    tree.write(output_file, encoding='UTF-8', xml_declaration=True)

    print(f"Created {output_file} with {count} feeds matching '{keyword}'")

if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("Usage: ./filter-opml.py <keyword>")
        sys.exit(1)

    filter_opml('list.opml', f'filtered-{sys.argv[1]}.opml', sys.argv[1])
```

**Usage:**
```bash
chmod +x filter-opml.py
./filter-opml.py politics
./filter-opml.py technology
./filter-opml.py nytimes
```

---

## Troubleshooting

### Common Issues

**Issue: OPML import fails in RSS reader**
```bash
# Validate OPML syntax
xmllint --noout list.opml

# Check for encoding issues
file list.opml

# Ensure proper line endings
dos2unix list.opml  # If needed
```

**Issue: Feed URLs return 404 or errors**
```bash
# Test individual feed
curl -I "http://example.com/feed.xml"

# Many feeds have moved or changed - this is expected for 8-year-old list
```

**Issue: Duplicate feeds imported**
```bash
# Check for duplicates before import
sort list.txt | uniq -d
```

### Getting Help

If you encounter issues:
1. Check the [Feed Guide](feed-guide.md) for format information
2. Review the [Contributing Guide](contributing.md) for reporting issues
3. Open a GitHub issue with details

---

## Quick Reference Summary

| Task | Command |
|------|---------|
| Download OPML | `wget https://raw.githubusercontent.com/.../list.opml` |
| Download TXT | `wget https://raw.githubusercontent.com/.../list.txt` |
| Count feeds | `wc -l list.txt` |
| Search feeds | `grep -i "keyword" list.txt` |
| Validate OPML | `xmllint --noout list.opml` |
| Extract URLs | `grep 'xmlUrl=' list.opml \| sed ...` |
| Test feed | `curl -I "URL"` |
| Find duplicates | `sort list.txt \| uniq -d` |
| Count by domain | `awk -F/ '{print $3}' list.txt \| sort \| uniq -c` |

---

## Additional Resources

- **OPML Specification:** http://dev.opml.org/spec2.html
- **RSS 2.0 Specification:** https://www.rssboard.org/rss-specification
- **Atom Specification:** https://tools.ietf.org/html/rfc4287
- **River5 Documentation:** https://github.com/scripting/river5
- **feedparser Documentation:** https://feedparser.readthedocs.io/

---

*For more information, see [README.md](README.md) or [claude.md](../claude.md).*
