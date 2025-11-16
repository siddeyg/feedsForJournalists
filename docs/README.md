# Documentation Index

Welcome to the feedsForJournalists documentation. This directory contains comprehensive guides, references, and usage examples for working with this curated RSS feed collection.

## Documentation Files

### Core Documentation
- **[Command Reference](command-reference.md)** - Complete guide to using the feed lists with examples
- **[Feed Guide](feed-guide.md)** - Information about the feeds included and how to use them
- **[Contributing Guide](contributing.md)** - How to contribute new feeds to the project

### Project Information
- **[../claude.md](../claude.md)** - Comprehensive technical analysis of the project
- **[../readme.md](../readme.md)** - Original project README by Dave Winer

## Quick Start

### Import Feeds to Your RSS Reader

**Method 1: OPML Import (Recommended)**
1. Download `list.opml` from this repository
2. Open your RSS reader (Feedly, NewsBlur, etc.)
3. Look for "Import" or "Import OPML" option
4. Select the downloaded `list.opml` file
5. Confirm import - all 129 feeds will be added

**Method 2: Manual Addition**
1. Open `list.txt` to view all feed URLs
2. Copy individual feed URLs you want
3. Add them manually to your RSS reader

### Use with River5
```bash
# Clone River5 (if not already installed)
git clone https://github.com/scripting/river5.git

# Place list.opml in River5 lists directory
cp list.opml river5/lists/

# Configure River5 to use this list
# Follow River5 documentation for setup
```

## Documentation Overview

### For End Users
- **Getting Started:** See [Command Reference](command-reference.md) for basic usage
- **RSS Reader Setup:** See [Feed Guide](feed-guide.md) for detailed reader instructions
- **Feed Information:** Browse [Feed Guide](feed-guide.md) for feed descriptions

### For Contributors
- **Adding Feeds:** Read [Contributing Guide](contributing.md)
- **Feed Criteria:** See inclusion guidelines in [Contributing Guide](contributing.md)
- **Pull Request Process:** Detailed in [Contributing Guide](contributing.md)

### For Developers
- **Technical Analysis:** Complete project analysis in [claude.md](../claude.md)
- **Architecture:** System design in [claude.md](../claude.md)
- **Data Formats:** Format specifications in [Feed Guide](feed-guide.md)

## File Formats

### OPML Format (list.opml)
- **Type:** XML-based subscription list
- **Standard:** OPML 2.0
- **Use Case:** Import to RSS readers
- **Feeds:** 129 entries
- **Size:** 14 KB

### Plain Text Format (list.txt)
- **Type:** Simple text file
- **Format:** One URL per line
- **Use Case:** Manual processing, scripting
- **Feeds:** 130 entries
- **Size:** 6.0 KB

## Common Use Cases

### 1. Journalist Setup
Import OPML to follow comprehensive news coverage:
```bash
# Download the OPML file
wget https://raw.githubusercontent.com/scripting/feedsForJournalists/master/list.opml

# Import to your RSS reader via GUI
```

### 2. News Aggregation
Build a River5 news river:
```bash
# See command-reference.md for complete River5 setup
```

### 3. Custom Scripts
Parse feeds for custom applications:
```bash
# Read feeds from text file
while IFS= read -r feed_url; do
    echo "Processing: $feed_url"
    # Your custom logic here
done < list.txt
```

### 4. Research & Monitoring
Track news across multiple sources for analysis.

## Project Statistics

| Metric | Value |
|--------|-------|
| Total Feeds | 129-130 |
| Format Types | RSS 2.0, Atom |
| Geographic Coverage | International |
| Major Sources | NYT, WaPo, BBC, Guardian, Reuters, AP |
| Categories | News, Politics, Business, Tech, Arts |
| License | MIT |
| Created | January 2018 |

## Support & Community

### Getting Help
- **Issues:** Open an issue on GitHub
- **Questions:** Comment on existing issues
- **Discussions:** Use GitHub Discussions (if enabled)

### Related Projects
- **River5:** News aggregation software by Dave Winer
- **scripting.com:** Dave Winer's blog on news technology

## License

This project is licensed under the MIT License. See [../LICENSE](../LICENSE) for details.

## Updates

**Last Documentation Update:** November 16, 2025
**Project Last Update:** January 19, 2018

*Note: The feed list may need maintenance as some feeds from 2018 may have changed or moved.*

---

For detailed technical analysis, see [claude.md](../claude.md).
For usage examples, see [Command Reference](command-reference.md).
To contribute, see [Contributing Guide](contributing.md).
