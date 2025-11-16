# Feed Guide

Comprehensive guide to the feeds included in feedsForJournalists and how to use them effectively.

---

## Table of Contents

1. [Overview](#overview)
2. [Feed Formats](#feed-formats)
3. [Feed Categories](#feed-categories)
4. [Major Sources](#major-sources)
5. [RSS Reader Setup](#rss-reader-setup)
6. [Feed Management Tips](#feed-management-tips)
7. [Troubleshooting](#troubleshooting)

---

## Overview

The feedsForJournalists collection contains **129-130 curated RSS/Atom feeds** specifically selected for journalists and news professionals. The feeds cover diverse perspectives and include major news organizations, specialized publications, technology news, and expert commentary.

### Key Statistics
- **Total Feeds:** 129 (OPML) / 130 (TXT)
- **Format Types:** RSS 2.0, Atom
- **Geographic Coverage:** International (US, UK, Canada, Germany, etc.)
- **Content Categories:** News, Politics, Business, Technology, Arts, Science, Media
- **Last Updated:** January 19, 2018

### Philosophy

Feeds are included based on relevance to journalism and informed citizenry, **not** based on agreement or disagreement with their editorial stance. The goal is comprehensive coverage representing multiple perspectives.

---

## Feed Formats

### RSS 2.0

**What is RSS?**
RSS (Really Simple Syndication) is an XML-based format for distributing web content. RSS feeds allow users to access updates from websites in a standardized format.

**RSS Feed Structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>Feed Title</title>
    <link>https://example.com</link>
    <description>Feed description</description>
    <item>
      <title>Article Title</title>
      <link>https://example.com/article</link>
      <description>Article summary</description>
      <pubDate>Mon, 15 Nov 2025 12:00:00 GMT</pubDate>
    </item>
  </channel>
</rss>
```

**RSS Example from list:**
```
http://www.nytimes.com/services/xml/rss/nyt/Politics.xml
```

### Atom

**What is Atom?**
Atom is an alternative XML-based syndication format, similar to RSS but with some technical improvements. Many modern feeds use Atom.

**Atom Feed Structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <title>Feed Title</title>
  <link href="https://example.com"/>
  <updated>2025-11-15T12:00:00Z</updated>
  <entry>
    <title>Article Title</title>
    <link href="https://example.com/article"/>
    <summary>Article summary</summary>
    <updated>2025-11-15T12:00:00Z</updated>
  </entry>
</feed>
```

**Atom Example from list:**
```
https://www.theguardian.com/world/rss
```

### OPML (Subscription Lists)

**What is OPML?**
OPML (Outline Processor Markup Language) is an XML format for subscription lists. It allows you to import multiple feeds at once into RSS readers.

**OPML Structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <head>
    <title>Feeds for Journalists list in OPML</title>
    <dateCreated>Wed, 17 Jan 2018 18:18:39 GMT</dateCreated>
    <dateModified>Fri, 19 Jan 2018 21:49:06 GMT</dateModified>
  </head>
  <body>
    <outline type="rss" xmlUrl="FEED_URL" text="Feed Title" />
  </body>
</opml>
```

**Key Elements:**
- `xmlUrl`: The actual RSS/Atom feed URL
- `text`: Human-readable feed name
- `type`: Usually "rss" (even for Atom feeds)

---

## Feed Categories

### News - General Coverage

**Major National News:**
- New York Times (multiple sections)
- Washington Post (multiple sections)
- Associated Press
- Reuters
- NPR

**International News:**
- BBC News (UK)
- The Guardian (UK)
- CBC (Canada)
- Al Jazeera English
- Deutsche Welle (Germany)
- Sputnik International

### Politics & Government

**Political Coverage:**
- NYT Politics
- WaPo Politics
- Politico
- Talking Points Memo
- ThinkProgress
- NPR Politics

**Commentary:**
- Paul Krugman (NYT columnist)
- James Fallows (The Atlantic)
- George Lakoff

### Business & Economics

**Business News:**
- NYT Business
- WaPo Business
- BBC Business
- Guardian Business
- Reuters Business
- AP Business News

### Technology

**Tech News:**
- Hacker News
- Techmeme
- Engadget
- Motherboard (Vice)
- The Verge (implied by tech coverage)

**Tech Commentary:**
- Stratechery by Ben Thompson
- Benedict Evans
- Om Malik

### Arts & Culture

**Arts Coverage:**
- NYT Arts
- NYT Books
- NYT Theater
- WaPo Entertainment
- Guardian Arts
- Guardian Books
- Guardian Music

### Science & Environment

**Science News:**
- NYT Science
- BBC Science & Environment
- Guardian Science

### Sports

**Sports Coverage:**
- NYT Sports
- WaPo Sports
- BBC Sport
- Guardian Sport

### Media & Journalism

**Media Industry:**
- Nieman Journalism Lab
- PressThink (Jay Rosen)
- Poynter
- MediaShift
- Mediagazer

---

## Major Sources

### The New York Times (16 feeds)

**Coverage Areas:**
- Politics
- Business
- Technology
- Science
- Arts
- Books
- Theater
- Sports
- World News
- U.S. National
- Regional (NY, Bay Area, etc.)

**Feed Examples:**
```
http://www.nytimes.com/services/xml/rss/nyt/Politics.xml
http://www.nytimes.com/services/xml/rss/nyt/Business.xml
http://www.nytimes.com/services/xml/rss/nyt/Technology.xml
```

### The Washington Post (10 feeds)

**Coverage Areas:**
- Politics
- National
- World
- Business
- Entertainment
- Sports
- Opinions

**Feed Examples:**
```
http://feeds.washingtonpost.com/rss/politics
http://feeds.washingtonpost.com/rss/business
```

### The Guardian (12 feeds)

**Coverage Areas:**
- World News
- UK News
- Business
- Technology
- Science
- Books
- Arts
- Music
- Culture
- Sport

**Feed Examples:**
```
https://www.theguardian.com/world/rss
https://www.theguardian.com/uk/technology/rss
```

### BBC News (6 feeds)

**Coverage Areas:**
- World News
- Business
- Technology
- Science & Environment
- Entertainment & Arts

**Feed Examples:**
```
http://feeds.bbci.co.uk/news/world/rss.xml
http://feeds.bbci.co.uk/news/business/rss.xml
```

### Associated Press (4 feeds)

**Coverage Areas:**
- Top Headlines
- Politics
- Business
- Technology

### Reuters (2 feeds)

**Coverage Areas:**
- World News
- Business News

### CBC - Canada (4 feeds)

**Coverage Areas:**
- Top Stories
- World
- Politics
- Technology

---

## RSS Reader Setup

### Choosing an RSS Reader

**Popular Options:**

1. **Feedly** (Web, iOS, Android)
   - Most popular modern RSS reader
   - Clean interface
   - Great mobile apps
   - Free tier available

2. **NewsBlur** (Web, iOS, Android)
   - Open source option
   - Intelligence training features
   - Social features
   - Free tier available

3. **Inoreader** (Web, iOS, Android)
   - Powerful filtering
   - Rules and automation
   - Great for power users
   - Free tier available

4. **The Old Reader** (Web)
   - Simple, Google Reader-like interface
   - Social features
   - Free tier available

5. **Thunderbird** (Desktop)
   - Built-in RSS support
   - No separate account needed
   - Part of email client

6. **Vienna** (Mac)
   - Native Mac application
   - Free and open source

### Import Process

**Step 1: Download OPML**
```bash
# Download from GitHub
wget https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml

# Or clone entire repository
git clone https://github.com/scripting/feedsForJournalists.git
```

**Step 2: Import to Reader**

Most readers have an import option:
1. Look for "Settings" or "Preferences"
2. Find "Import" or "Import OPML"
3. Select the `list.opml` file
4. Confirm import
5. Wait for feeds to load

**Step 3: Organize Feeds**

After import, you may want to:
- Create folders/categories
- Rename feeds for clarity
- Remove feeds you don't need
- Set update frequencies
- Configure notifications

### Recommended Organization

**By Topic:**
```
📁 Politics
  ├─ NYT Politics
  ├─ WaPo Politics
  └─ Politico

📁 Business
  ├─ NYT Business
  ├─ Reuters Business
  └─ BBC Business

📁 Technology
  ├─ Hacker News
  ├─ Techmeme
  └─ NYT Technology

📁 International
  ├─ BBC World
  ├─ Al Jazeera
  └─ Guardian World
```

**By Source:**
```
📁 New York Times
  ├─ Politics
  ├─ Business
  └─ Science

📁 Washington Post
  ├─ Politics
  ├─ National
  └─ World
```

**By Priority:**
```
📁 Must Read Daily
  ├─ NYT Politics
  ├─ AP Top Headlines
  └─ Hacker News

📁 Read Weekly
  ├─ Arts & Culture feeds
  └─ Commentary feeds
```

---

## Feed Management Tips

### Best Practices

**1. Start Small**
Don't import all 129 feeds at once if you're new to RSS:
- Start with 10-20 key sources
- Add more gradually as you develop reading habits
- Remove feeds that don't add value

**2. Use Folders/Categories**
Organize feeds by:
- Topic (Politics, Business, Tech)
- Priority (Daily, Weekly, Optional)
- Source (NYT, WaPo, BBC)
- Geographic region (US, International)

**3. Set Update Frequency**
- High-priority feeds: Check every hour
- Medium-priority: Check every 6 hours
- Low-priority: Check daily

**4. Use Filters and Rules**
Many readers allow filtering:
- Highlight keywords (e.g., "election", "climate")
- Auto-mark as read based on criteria
- Create smart folders based on content

**5. Manage Information Overload**
- Use "mark all as read" liberally
- Focus on headlines, not every article
- Set aside specific times for RSS reading
- Don't feel obligated to read everything

### Reading Strategies

**Daily Scan Method:**
1. Check high-priority feeds (30 min morning)
2. Scan headlines across all feeds
3. Star/save articles of interest
4. Read saved articles later
5. Mark rest as read

**Topic-Based Method:**
1. Monday: Politics feeds
2. Tuesday: Business feeds
3. Wednesday: Technology feeds
4. Thursday: International feeds
5. Friday: Culture/Arts feeds

**Triage Method:**
1. First pass: Scan all headlines (5 min)
2. Second pass: Read summaries of interesting items (15 min)
3. Third pass: Deep read saved articles (30+ min)

### Dealing with Feed Issues

**Feed is Dead or Moved:**
```bash
# Test feed URL
curl -I "http://example.com/feed.xml"

# If 404 or error, try:
# 1. Visit website and look for new RSS link
# 2. Search for "[site name] RSS feed"
# 3. Remove feed if no longer available
```

**Feed Updates Too Frequently:**
- Adjust update interval in reader settings
- Use digest mode if available
- Consider removing if too noisy

**Feed Never Updates:**
- Check if feed is still active on website
- Test URL manually
- Look for alternative feed URL
- Contact site administrator

**Duplicate Articles:**
- Check if you have same feed added twice
- Some sites publish same article to multiple feeds
- Use reader's duplicate detection if available

---

## Advanced Features

### Feed Filtering

**Keyword Highlighting:**
Set up keyword alerts for:
- Your beat or specialty
- Breaking news terms
- Names of interest
- Specific topics

**Content Filtering:**
- Filter out certain topics
- Only show articles with specific keywords
- Auto-categorize based on content

### Integration with Other Tools

**Save to Read Later:**
- Pocket
- Instapaper
- Readability
- Browser bookmarks

**Share to Social Media:**
- Twitter
- Facebook
- LinkedIn
- Buffer/Hootsuite

**Export to Note-Taking:**
- Evernote
- OneNote
- Notion
- Obsidian

### Automation

**IFTTT Recipes:**
```
IF new item in RSS feed
THEN save to Pocket

IF new item matching keyword
THEN send email notification

IF new item in specific feed
THEN post to Twitter
```

**Zapier Workflows:**
- RSS → Email digest
- RSS → Slack notification
- RSS → Google Sheets logging

---

## Troubleshooting

### Common Issues

**Problem: OPML import shows errors**
- **Solution:** Validate OPML file with `xmllint`
- Check for special characters or encoding issues
- Try importing in different reader

**Problem: Some feeds don't load**
- **Solution:** Wait for reader to refresh all feeds
- Many feeds from 2018 may have moved or closed
- Test individual feeds manually

**Problem: Too many articles**
- **Solution:** Use "mark all as read" function
- Reduce number of feeds
- Adjust update frequency
- Focus on folders/categories

**Problem: Reader is slow**
- **Solution:** Reduce number of active feeds
- Clear old articles/cache
- Use web-based reader instead of desktop
- Check internet connection

### Getting Help

**Resources:**
- Reader-specific help documentation
- RSS specification: https://www.rssboard.org/rss-specification
- OPML specification: http://dev.opml.org/spec2.html

**Community:**
- RSS reader forums
- Reddit: r/rss
- GitHub issues for this project

---

## Feed Health Status

**Note:** This list was last updated in January 2018. Some feeds may have:
- Moved to new URLs
- Changed format (RSS to Atom or vice versa)
- Been discontinued
- Required HTTPS instead of HTTP
- Been replaced by newer feeds

**Recommended:** Validate feeds before importing:
```bash
# See command-reference.md for validation scripts
./validate-feeds.sh
```

---

## Additional Resources

### RSS/Atom Specifications
- **RSS 2.0:** https://www.rssboard.org/rss-specification
- **Atom:** https://tools.ietf.org/html/rfc4287
- **RSS Best Practices:** https://www.rssboard.org/rss-profile

### OPML Resources
- **OPML 2.0 Spec:** http://dev.opml.org/spec2.html
- **OPML Validator:** http://validator.opml.org/

### Feed Discovery
- Look for RSS/Feed icons on websites
- Check page source for `<link rel="alternate" type="application/rss+xml">`
- Use RSS discovery tools/browser extensions

### Creating Your Own Feed List
If you want to customize or create your own list:
1. Start with this list as a base
2. Add feeds relevant to your beat
3. Remove feeds you don't need
4. Export from your reader as OPML
5. Share with colleagues

---

## Conclusion

The feedsForJournalists collection provides comprehensive coverage across news, politics, business, technology, and culture from diverse, high-quality sources. By importing these feeds into an RSS reader and organizing them effectively, journalists can stay informed across a wide range of topics and perspectives.

**Next Steps:**
1. Choose an RSS reader (recommend: Feedly or NewsBlur)
2. Import `list.opml`
3. Organize feeds into folders
4. Start reading and refine your selection
5. Consider contributing new feed suggestions

**See Also:**
- [Command Reference](command-reference.md) for technical usage
- [Contributing Guide](contributing.md) for suggesting new feeds
- [README](README.md) for documentation overview

---

*For questions or issues, please open a GitHub issue or refer to the project README.*
