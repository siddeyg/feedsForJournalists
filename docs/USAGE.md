# feedsForJournalists - Usage Guide

**A practical guide for journalists and RSS reader users**

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Importing into RSS Readers](#importing-into-rss-readers)
3. [Managing Your Subscriptions](#managing-your-subscriptions)
4. [Advanced Usage](#advanced-usage)
5. [Troubleshooting](#troubleshooting)

---

## Getting Started

### What You Need

1. **An RSS Reader** - Choose from:
   - **Web-based:** Feedly, Inoreader, The Old Reader, NewsBlur
   - **Desktop:** NetNewsWire (Mac), Thunderbird (All platforms), FeedReader (Windows)
   - **Mobile:** Reeder (iOS), Feedly (iOS/Android), Inoreader (iOS/Android)

2. **The Feed List** - Download from:
   - **OPML format:** https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml
   - **Plain text:** https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt

### Quick Start (5 Minutes)

1. **Download the OPML file** (right-click → Save As)
2. **Open your RSS reader**
3. **Find the Import function** (usually in Settings or File menu)
4. **Select the downloaded list.opml file**
5. **Wait for import to complete** (1-5 minutes)
6. **Start reading!**

---

## Importing into RSS Readers

### Feedly (Web/Mobile)

**Steps:**
1. Go to https://feedly.com and sign in
2. Click the **Feedly logo** (top left) → **Organize**
3. Scroll down and click **Import OPML**
4. Click **Choose File** and select `list.opml`
5. Click **Import**
6. Wait for confirmation message
7. Feeds will appear in your feed list

**Tips:**
- Feedly will automatically organize feeds by source
- You can create custom categories afterward
- Use the "Save for Later" feature for important articles

### Inoreader (Web/Mobile)

**Steps:**
1. Go to https://www.inoreader.com and log in
2. Click the **hamburger menu** (☰) → **Import/Export**
3. Under "Import subscriptions," click **Browse**
4. Select `list.opml`
5. Click **Upload**
6. Confirm import

**Tips:**
- Inoreader supports advanced rules and filters
- Use folders to categorize feeds after import
- Enable "Broadcast" to share articles publicly

### NetNewsWire (Mac/iOS)

**Steps:**
1. Open **NetNewsWire**
2. Go to **File** → **Import Subscriptions...**
3. Select `list.opml`
4. Click **Import**
5. Choose an account (On My Mac, iCloud, Feedly, etc.)
6. Wait for sync

**Tips:**
- NetNewsWire is completely free and open-source
- Supports iCloud sync between Mac and iOS
- Very fast and privacy-focused (no tracking)

### Thunderbird (All Platforms)

**Steps:**
1. Open **Thunderbird**
2. Click **Tools** → **Import...**
3. Select **Feed subscriptions (OPML)**
4. Click **Next**
5. Browse to `list.opml` and select it
6. Click **Finish**
7. Feeds appear in the "Blogs & News Feeds" section

**Tips:**
- Thunderbird is an email client that also handles RSS
- Great if you want everything in one app
- Supports offline reading

### The Old Reader (Web)

**Steps:**
1. Go to https://theoldreader.com and sign in
2. Click your **username** (top right) → **Feeds** → **Import**
3. Click **Choose File** and select `list.opml`
4. Click **Import**
5. Wait for completion message

**Tips:**
- The Old Reader has a classic Google Reader interface
- Good social features (share with friends)
- Supports keyboard shortcuts

### NewsBlur (Web/Mobile)

**Steps:**
1. Go to https://newsblur.com and log in
2. Click the **hamburger menu** → **Manage** → **Import Feeds**
3. Click **Choose File** and select `list.opml`
4. Click **Import**
5. Review import report

**Tips:**
- NewsBlur has excellent text analysis features
- Supports custom filters and training
- Premium features available with subscription

---

## Managing Your Subscriptions

### After Import: Organization Tips

#### 1. Create Categories

Organize feeds into folders:

**Suggested Categories:**
- **Daily News** - Major news organizations (NYT, BBC, Reuters)
- **Technology** - Tech news and blogs
- **Opinion & Analysis** - Columnists and commentators
- **International** - Non-US sources
- **Specialized** - Journalism trade publications
- **Aggregators** - Hacker News, Memeorandum

**How to Categorize (Feedly example):**
1. Drag and drop feeds into folders
2. Or right-click feed → **Organize** → **Move to folder**

#### 2. Set Reading Priorities

**Mark as "Must Read":**
- Primary news sources you check daily
- Journalists you follow closely
- Breaking news feeds

**Mark as "When Time Permits":**
- Long-form journalism
- Analysis and opinion pieces
- Specialized topics

**Consider Removing:**
- Duplicate coverage (if NYT and WaPo cover the same topics)
- Feeds that publish too frequently
- Sources that don't match your interests

#### 3. Adjust Update Frequencies

Most RSS readers let you set how often to check feeds:

- **Breaking news feeds:** Every 15-30 minutes
- **Daily news:** Every 1-2 hours
- **Opinion/analysis:** Every 6-12 hours
- **Weekly publications:** Once per day

### Customization Strategies

#### Strategy 1: The Minimalist

Keep only 20-30 essential feeds:
- 5-10 major news organizations
- 5 individual journalists you trust
- 5 specialized sources for your beat
- 3-5 aggregators for broader coverage

**Benefit:** Less overwhelming, easier to keep up

#### Strategy 2: The Completist

Keep all 130+ feeds:
- Use folders extensively
- Read by priority level
- Use "mark all as read" liberally
- Focus on headlines, click through for details

**Benefit:** Comprehensive coverage, nothing missed

#### Strategy 3: The Curator

Mix of imported feeds plus your own additions:
- Start with 50-70 feeds from the list
- Add specialized feeds for your interests
- Remove feeds that don't deliver value
- Regularly review and prune

**Benefit:** Personalized, optimized for your needs

---

## Advanced Usage

### Programmatic Access

If you're building tools or scripts:

#### Fetch Feed List Programmatically

**Using curl:**
```bash
curl -o feeds.txt https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt
```

**Using Python:**
```python
import requests

url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt'
response = requests.get(url)
feeds = response.text.strip().split('\n')

print(f"Loaded {len(feeds)} feeds")
for feed in feeds[:5]:
    print(feed)
```

**Using JavaScript:**
```javascript
fetch('https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt')
  .then(res => res.text())
  .then(text => {
    const feeds = text.trim().split('\n');
    console.log(`Loaded ${feeds.length} feeds`);
    feeds.forEach(feed => console.log(feed));
  });
```

### Building Custom Aggregators

Use the feed list as input for custom news aggregation:

```python
import feedparser

# Fetch feed list
import requests
url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt'
feed_urls = requests.get(url).text.strip().split('\n')

# Parse each feed
all_articles = []
for feed_url in feed_urls[:10]:  # Start with first 10 for testing
    try:
        feed = feedparser.parse(feed_url)
        for entry in feed.entries[:5]:  # Get 5 latest from each
            all_articles.append({
                'title': entry.title,
                'link': entry.link,
                'published': entry.get('published', 'No date'),
                'source': feed.feed.title
            })
    except Exception as e:
        print(f"Error parsing {feed_url}: {e}")

# Sort by date (if available)
all_articles.sort(key=lambda x: x['published'], reverse=True)

# Display
for article in all_articles[:20]:
    print(f"{article['source']}: {article['title']}")
    print(f"  {article['link']}\n")
```

### Creating Filtered Lists

Extract specific categories:

```python
# List of technology news feeds
tech_keywords = ['tech', 'wired', 'engadget', 'ars', 'verge']

# Fetch OPML and parse
from xml.etree import ElementTree as ET
import requests

opml_url = 'https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml'
opml_content = requests.get(opml_url).text
root = ET.fromstring(opml_content)

tech_feeds = []
for outline in root.findall('.//outline'):
    text = outline.get('text', '').lower()
    url = outline.get('xmlUrl', '')
    if any(keyword in text or keyword in url for keyword in tech_keywords):
        tech_feeds.append({
            'title': outline.get('text'),
            'url': url
        })

print(f"Found {len(tech_feeds)} technology feeds:")
for feed in tech_feeds:
    print(f"  {feed['title']}: {feed['url']}")
```

### Monitoring for Updates

Track when the feed list changes:

```bash
#!/bin/bash
# Save as monitor_feeds.sh

FEED_URL="https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.txt"
CACHE_FILE="feeds_cache.txt"

# Download current version
curl -s "$FEED_URL" > feeds_new.txt

# Compare with cached version
if [ -f "$CACHE_FILE" ]; then
    echo "Checking for changes..."
    diff "$CACHE_FILE" feeds_new.txt > changes.diff

    if [ -s changes.diff ]; then
        echo "Changes detected!"
        cat changes.diff
        # Optional: Send notification email
    else
        echo "No changes"
    fi
fi

# Update cache
mv feeds_new.txt "$CACHE_FILE"
```

---

## Troubleshooting

### Common Issues

#### Issue: Import Fails

**Symptoms:** RSS reader shows error when importing OPML

**Solutions:**
1. **Check file download:** Ensure `list.opml` is complete (should be ~14KB)
2. **Try different browser:** Download with Chrome/Firefox if Safari failed
3. **Validate OPML:** Open in text editor, check for XML errors
4. **Import in smaller batches:** Copy OPML, remove some feeds, try again

#### Issue: Too Many Feeds

**Symptoms:** Overwhelmed by volume of articles

**Solutions:**
1. **Create priority system:** Read high-priority feeds first
2. **Use "mark all as read":** Don't feel obligated to read everything
3. **Remove duplicates:** Multiple feeds may cover same stories
4. **Set time limits:** 30 minutes in morning, 30 minutes in evening
5. **Focus on headlines:** Click through only on interesting stories

#### Issue: Feeds Not Updating

**Symptoms:** No new articles appearing

**Solutions:**
1. **Check refresh settings:** Ensure RSS reader is polling feeds
2. **Manual refresh:** Force update in reader settings
3. **Verify feed URL:** Some feeds may have moved or been discontinued
4. **Check internet connection:** Reader needs connectivity to fetch feeds
5. **Review feed status:** Some feeds update infrequently (weekly, etc.)

#### Issue: Broken Feeds

**Symptoms:** Error messages for specific feeds

**Solutions:**
1. **Skip the feed:** Not all feeds may be active
2. **Search for updated URL:** Site may have moved feed
3. **Remove from list:** Unsubscribe from broken feeds
4. **Report to project:** Open GitHub issue to notify maintainer

#### Issue: Duplicate Articles

**Symptoms:** Same article appears multiple times

**Solutions:**
1. **Check for duplicate feeds:** May have subscribed to same feed twice
2. **Syndication:** Some articles appear on multiple sites (expected)
3. **Use deduplication:** Some readers (Inoreader) have built-in deduplication
4. **Accept some overlap:** Major stories will be covered by multiple sources

### Best Practices

1. **Start Small:** Import all, then unsubscribe from feeds you don't want
2. **Regular Pruning:** Monthly review to remove low-value feeds
3. **Use Folders:** Organize by topic, priority, or update frequency
4. **Scan Headlines:** You don't need to read every article
5. **Save for Later:** Use bookmarking features for longer articles
6. **Mobile + Desktop:** Use reader with sync across devices
7. **Keyboard Shortcuts:** Learn shortcuts for faster navigation
8. **Share Discoveries:** Forward interesting articles to colleagues

---

## RSS Reader Comparison

| Reader | Platform | Price | Best For | OPML Import |
|--------|----------|-------|----------|-------------|
| Feedly | Web, iOS, Android | Free/Premium | Beginners, visual interface | ✓ Yes |
| Inoreader | Web, iOS, Android | Free/Premium | Power users, filtering | ✓ Yes |
| NetNewsWire | Mac, iOS | Free | Mac users, privacy | ✓ Yes |
| The Old Reader | Web | Free/Premium | Google Reader nostalgia | ✓ Yes |
| NewsBlur | Web, iOS, Android | Premium | Text analysis, training | ✓ Yes |
| Thunderbird | Windows, Mac, Linux | Free | Email + RSS combo | ✓ Yes |
| Reeder | iOS, Mac | Paid | Beautiful interface | ✓ Yes |
| FeedReader | Windows | Free | Windows desktop | ✓ Yes |

---

## Productivity Tips

### Reading Workflow

**Morning Routine (15-30 minutes):**
1. Check "Breaking News" folder
2. Scan headlines in "Daily News" folder
3. Read 3-5 full articles
4. Save longer pieces for later

**Afternoon Check (10 minutes):**
1. Quick scan for breaking news
2. Check specific beats/topics
3. Mark remainder as read

**Evening Deep Dive (30-60 minutes):**
1. Read saved articles
2. Browse "Analysis & Opinion" folder
3. Check weekly/specialized publications

### Article Management

**Three-Tier System:**
1. **Read Now:** Breaking news, urgent items
2. **Read Today:** Important but not urgent
3. **Read This Week:** Long-form, analysis, archives

**Tagging System:**
- `#urgent` - Breaking news
- `#story-ideas` - Potential article topics
- `#research` - Background information
- `#share` - Forward to colleagues
- `#follow-up` - Track developing stories

---

## Going Further

### Learn More About RSS

- **What is RSS?** https://en.wikipedia.org/wiki/RSS
- **RSS History:** https://cyber.harvard.edu/rss/rss.html
- **OPML Specification:** http://opml.org/spec2.opml

### Alternative Uses

1. **Research Database:** Archive feeds for content analysis
2. **News Monitoring:** Track mentions and trends
3. **Competitive Intelligence:** Monitor competitor coverage
4. **Beat Coverage:** Comprehensive source tracking for your beat
5. **Teaching Tool:** Show students how journalists aggregate sources

---

## Getting Help

**For RSS Reader Issues:**
- Check reader's documentation/help center
- Contact reader's support team

**For Feed List Issues:**
- **GitHub Issues:** https://github.com/scripting/feedsForJournalists/issues
- **Feed Suggestions:** https://github.com/scripting/feedsForJournalists/issues/3

**For General RSS Questions:**
- **Reddit:** r/rss community
- **RSS Documentation:** Reader-specific forums

---

**Document Version:** 1.0
**Last Updated:** November 16, 2025

**Happy reading! 📰**
