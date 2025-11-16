# Contributing Guide

Thank you for your interest in contributing to feedsForJournalists! This guide explains how to suggest new feeds, report issues, and contribute to the project.

---

## Table of Contents

1. [How to Contribute](#how-to-contribute)
2. [Feed Inclusion Criteria](#feed-inclusion-criteria)
3. [Suggesting New Feeds](#suggesting-new-feeds)
4. [Reporting Issues](#reporting-issues)
5. [Pull Request Process](#pull-request-process)
6. [Technical Guidelines](#technical-guidelines)
7. [Code of Conduct](#code-of-conduct)

---

## How to Contribute

There are several ways to contribute to this project:

### 1. Suggest New Feeds
Submit RSS/Atom feeds that would be valuable for journalists to follow.

### 2. Report Dead/Broken Feeds
Let us know if any feeds are no longer working or have moved to new URLs.

### 3. Improve Documentation
Help improve this documentation with clarifications, examples, or corrections.

### 4. Validate Feeds
Run validation scripts and report feed health status.

### 5. Share Use Cases
Describe how you're using the feed list in your workflow.

---

## Feed Inclusion Criteria

### What Feeds Should Be Included?

Feeds are included based on **relevance to journalism and informed citizenry**, not based on agreement or disagreement with their editorial perspective.

**Good candidates include:**

✓ **Professional News Organizations**
- Major national and international newspapers
- News wire services (AP, Reuters, etc.)
- Broadcast news services (NPR, BBC, etc.)
- Regional news outlets of significance

✓ **Specialized Journalism**
- Investigative journalism outlets
- Media criticism and journalism analysis
- Beat-specific publications (tech, business, science)

✓ **Expert Commentary**
- Journalists' personal blogs
- Subject matter experts
- Respected analysts and commentators

✓ **Media Industry News**
- Journalism trade publications
- Media analysis
- Press criticism

✓ **Diverse Perspectives**
- International sources
- Alternative viewpoints
- Underrepresented perspectives

### What Feeds Should NOT Be Included?

✗ **Not Appropriate:**
- Purely promotional content
- Personal blogs without journalistic focus
- Spam or low-quality content
- Sites that don't provide RSS/Atom feeds
- Inactive or rarely updated feeds
- Paywalled content without RSS access

### Neutrality Principle

**Important:** Feeds are evaluated on quality and relevance, not on whether we agree with their perspective. The goal is comprehensive coverage representing multiple viewpoints. A feed providing information that informed people should know about is appropriate, regardless of its editorial stance.

---

## Suggesting New Feeds

### Option 1: GitHub Issue (Simple)

**For non-technical users:**

1. Go to the [GitHub repository](https://github.com/scripting/feedsForJournalists)
2. Click "Issues" tab
3. Click "New Issue"
4. Use this template:

```markdown
**Feed Suggestion**

**Feed Name:** [e.g., ProPublica]
**Feed URL:** [e.g., https://www.propublica.org/feeds/propublica/main]
**Website:** [e.g., https://www.propublica.org]

**Why this feed should be included:**
[Explain why this feed is valuable for journalists - e.g., "ProPublica is a Pulitzer Prize-winning investigative journalism organization focused on public interest stories."]

**Category/Topic:** [e.g., Investigative Journalism, Politics, etc.]

**Geographic Focus:** [e.g., United States, International, Regional]

**Update Frequency:** [e.g., Daily, Weekly]
```

5. Submit the issue

### Option 2: Pull Request (Technical)

**For technical users:**

1. Fork the repository
2. Clone your fork
3. Create a new branch
4. Add the feed to BOTH files (see below)
5. Commit your changes
6. Submit a pull request

**Detailed steps:**

```bash
# Fork the repository on GitHub, then:

# Clone your fork
git clone https://github.com/YOUR_USERNAME/feedsForJournalists.git
cd feedsForJournalists

# Create a new branch
git checkout -b add-feed-NAME

# Add feed URL to list.txt
echo "https://example.com/feed.xml" >> list.txt

# Add feed to list.opml (see format below)
# Edit list.opml manually to add:
# <outline type="rss" xmlUrl="https://example.com/feed.xml" text="Feed Name" />

# Commit changes
git add list.txt list.opml
git commit -m "Add [Feed Name] feed"

# Push to your fork
git push origin add-feed-NAME

# Go to GitHub and create a pull request
```

---

## Reporting Issues

### Dead or Broken Feeds

If you find a feed that no longer works:

1. Verify the feed is actually dead (test the URL)
2. Try to find the new URL (if feed moved)
3. Create a GitHub issue with:

```markdown
**Dead Feed Report**

**Feed Name:** [e.g., Example News Politics]
**Current URL:** [e.g., http://example.com/old-feed.xml]
**Error:** [e.g., 404 Not Found, Connection Timeout]

**New URL (if found):** [e.g., https://example.com/new-feed.xml]

**Verification:**
- [ ] I tested the URL and confirmed it doesn't work
- [ ] I searched for a replacement URL
- [ ] I checked the website for new RSS links
```

### Feed Quality Issues

Report feeds with:
- Formatting problems
- Broken content
- Misleading titles
- Technical issues

### Documentation Issues

Found a typo or error in documentation?
- Create an issue or
- Submit a pull request with the fix

---

## Pull Request Process

### Before Submitting

**1. Test the Feed**
```bash
# Verify feed is accessible
curl -I "https://example.com/feed.xml"

# Check feed content
curl "https://example.com/feed.xml" | head -50

# Validate as RSS/Atom
# Use online validator or xmllint
```

**2. Verify No Duplicates**
```bash
# Check if feed already exists
grep "example.com" list.txt
grep "example.com" list.opml
```

**3. Validate OPML Syntax**
```bash
# Ensure OPML is well-formed
xmllint --noout list.opml
```

### Submitting a Pull Request

**1. Create Descriptive Title**
```
Good: "Add ProPublica investigative journalism feed"
Good: "Update NYT Politics feed URL"
Good: "Remove dead Gawker feeds"

Bad: "Add feed"
Bad: "Update"
Bad: "Changes"
```

**2. Write Clear Description**
```markdown
## Description
Add ProPublica's main RSS feed to the collection.

## Rationale
ProPublica is a Pulitzer Prize-winning nonprofit investigative
journalism organization that produces important public interest stories.

## Checklist
- [x] Feed URL tested and verified working
- [x] Added to both list.txt and list.opml
- [x] No duplicate entries
- [x] OPML validates correctly
- [x] Feed updates regularly (tested)
```

**3. Single Purpose**
- One feed per pull request (or related group)
- Don't mix unrelated changes
- Keep commits focused

**4. Follow Format**

**For list.txt:**
```bash
# Just add the URL, one per line
https://example.com/feed.xml
```

**For list.opml:**
```xml
<!-- Add within <body> section -->
<outline type="rss"
         xmlUrl="https://example.com/feed.xml"
         text="Feed Name" />
```

**Important OPML formatting:**
- Use proper XML escaping (`&amp;` for `&`, etc.)
- Include both `xmlUrl` and `text` attributes
- Use `type="rss"` even for Atom feeds
- Maintain consistent indentation (2 or 4 spaces)
- Update `<dateModified>` in `<head>` section

---

## Technical Guidelines

### File Format Requirements

**list.txt:**
- One URL per line
- HTTPS preferred over HTTP
- No empty lines except at end of file
- Unix line endings (LF, not CRLF)
- UTF-8 encoding

**list.opml:**
- Valid XML (must parse with xmllint)
- OPML 2.0 format
- UTF-8 encoding with XML declaration
- Proper XML escaping for special characters
- Update `<dateModified>` when making changes

### OPML Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <head>
    <title>Feeds for Journalists list in OPML</title>
    <link>https://github.com/scripting/feedsForJournalists</link>
    <dateCreated>Wed, 17 Jan 2018 18:18:39 GMT</dateCreated>
    <dateModified>Sat, 16 Nov 2025 15:30:00 GMT</dateModified>
  </head>
  <body>
    <outline type="rss" xmlUrl="URL1" text="Feed 1" />
    <outline type="rss" xmlUrl="URL2" text="Feed 2" />
    <!-- Add new feeds here -->
  </body>
</opml>
```

### Validation Commands

**Validate OPML:**
```bash
# Check XML syntax
xmllint --noout list.opml

# Pretty print (if reformatting)
xmllint --format list.opml > list-formatted.opml
```

**Check for duplicates:**
```bash
# In list.txt
sort list.txt | uniq -d

# In list.opml
grep 'xmlUrl=' list.opml | sort | uniq -d
```

**Verify sync between files:**
```bash
# Count entries
txt_count=$(grep -v '^$' list.txt | wc -l)
opml_count=$(grep -c 'type="rss"' list.opml)
echo "TXT: $txt_count, OPML: $opml_count"
```

### Testing Feeds

**Test feed accessibility:**
```bash
# Check HTTP status
curl -I "https://example.com/feed.xml"

# Should return: HTTP/1.1 200 OK
```

**Test feed content:**
```bash
# Fetch and display feed
curl "https://example.com/feed.xml"

# Check it contains valid RSS/Atom
curl "https://example.com/feed.xml" | grep -E '<rss|<feed'
```

**Automated validation script:**
```bash
#!/bin/bash
# test-feed.sh

FEED_URL="$1"

if [ -z "$FEED_URL" ]; then
    echo "Usage: $0 <feed-url>"
    exit 1
fi

echo "Testing: $FEED_URL"

# Check HTTP status
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "$FEED_URL")
echo "HTTP Status: $HTTP_CODE"

if [ "$HTTP_CODE" -eq 200 ]; then
    echo "✓ Feed is accessible"

    # Check content type
    CONTENT_TYPE=$(curl -s -I "$FEED_URL" | grep -i "content-type")
    echo "Content-Type: $CONTENT_TYPE"

    # Check for RSS/Atom
    if curl -s "$FEED_URL" | grep -qE '<rss|<feed'; then
        echo "✓ Valid RSS/Atom feed detected"
    else
        echo "✗ Warning: Doesn't appear to be RSS/Atom"
    fi
else
    echo "✗ Feed is not accessible (HTTP $HTTP_CODE)"
fi
```

**Usage:**
```bash
chmod +x test-feed.sh
./test-feed.sh "https://example.com/feed.xml"
```

---

## Code of Conduct

### Our Standards

**Positive behaviors:**
- Being respectful of differing viewpoints
- Accepting constructive criticism
- Focusing on what's best for the community
- Showing empathy toward others

**Unacceptable behaviors:**
- Trolling, insulting, or derogatory comments
- Public or private harassment
- Publishing others' private information
- Other conduct inappropriate in a professional setting

### Scope

This Code of Conduct applies to:
- GitHub repository interactions
- Issue discussions
- Pull request comments
- Any project-related communication

### Enforcement

Instances of unacceptable behavior may be reported by opening an issue or contacting project maintainers. All complaints will be reviewed and investigated.

---

## Review Process

### What Happens After You Submit?

1. **Initial Review**
   - Maintainers review submission
   - Check against inclusion criteria
   - Verify technical requirements

2. **Feedback**
   - May request changes or clarification
   - May ask for additional information
   - May suggest improvements

3. **Decision**
   - **Accepted:** PR merged or issue marked for inclusion
   - **Declined:** Explanation provided
   - **Needs Work:** Changes requested

### Timeline

- **Issues:** Usually reviewed within 1-2 weeks
- **Pull Requests:** Usually reviewed within 1 week
- **Urgent fixes:** Faster review for broken feeds

**Note:** This is a community project. Response times may vary based on maintainer availability.

---

## Additional Contributions

### Documentation

Help improve documentation:
- Fix typos or errors
- Add examples
- Clarify instructions
- Translate to other languages (if applicable)

**Process:**
1. Fork repository
2. Edit documentation files in `/docs`
3. Submit pull request

### Scripts and Tools

Create helpful utilities:
- Feed validation scripts
- Format conversion tools
- Analysis scripts
- Integration examples

**Share via:**
- Pull request (if belongs in main repo)
- Separate repository with link
- GitHub Gist with reference

### Use Cases and Tutorials

Write about:
- How you use the feed list
- Integration with specific tools
- Workflow examples
- Tips and tricks

**Share via:**
- Blog post (link in issue)
- Tutorial document (pull request)
- Video tutorial (link in issue)

---

## Questions?

**Need help?**
- Open a GitHub issue with your question
- Check existing issues for similar questions
- Review documentation in `/docs` directory

**Want to discuss major changes?**
- Open an issue first to discuss
- Get feedback before investing time
- Ensure alignment with project goals

---

## License

By contributing to this project, you agree that your contributions will be licensed under the same MIT License that covers the project.

See [LICENSE](../LICENSE) for details.

---

## Thank You!

Your contributions help make this resource valuable for journalists worldwide. Whether you're suggesting a single feed or maintaining multiple feeds, your effort is appreciated!

**Recognition:**
- Contributors are acknowledged in project history
- Significant contributions may be highlighted
- All contributions improve journalism resources

---

**Ready to contribute?**
- [Suggest a feed via GitHub Issue](https://github.com/scripting/feedsForJournalists/issues/new)
- [Submit a pull request](https://github.com/scripting/feedsForJournalists/compare)
- [Report a problem](https://github.com/scripting/feedsForJournalists/issues/new)

*For more information, see [README](README.md) or [claude.md](../claude.md).*
