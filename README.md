# 🔍 NEOSEARCH v9.0 - Enterprise OSINT Intelligence Platform

Advanced digital footprint analysis and username reconnaissance tool with intelligent features for social engineering investigations.

## ✨ Features

### Core Scanning
- **Multi-Platform Reconnaissance**: Scans 40+ platforms across 7 categories
- **Concurrent Scanning**: Lightning-fast parallel HTTP requests (20 workers)
- **Smart Detection**: Automatically identifies found accounts vs. 404s
- **Real-time Progress**: Live progress bar with speed metrics

### Advanced Analysis
- **Avatar Extraction**: Downloads and saves profile pictures from found accounts
- **Telegram Deep Lookup**: 
  - Public HTML scraping for basic info (title, description, members)
  - Optional Bot API integration for authenticated data
  
### Location & Name Intelligence
- **Auto IP Geolocation**: Automatically detects your location from IP address
- **Name Variant Generation**: Creates 60+ username variants (truncations, numbers, leet speak)
- **Location-aware Search**: Scans platforms for name variants and flags location matches
- **Nearby Account Discovery**: Find related accounts in your geographic area

### Phone Number Lookup
- **Phone Number Parsing**: Normalizes and validates phone numbers
- **Service Detection**: Checks WhatsApp, Telegram, Instagram, Twitter, Facebook
- **Cross-Platform Search**: Searches social media for phone number mentions
- **Profile Linking**: Finds accounts linked to specific phone numbers

### Similar Profile Analysis
- **Database Correlation**: Searches previous scans for similar usernames
- **Account Clustering**: Identifies accounts belonging to same person
- **Similarity Scoring**: Calculates percentage match with historical data

### Reports & Export
- **JSON Reports**: Complete structured data export with all metadata
- **HTML Reports**: Beautiful visual reports with statistics
- **Avatar Collections**: Organized profile pictures in `reports/avatars/`
- **Timestamps**: Automatic naming with date/time for organization

## 🚀 Quick Start

### Basic Usage
```powershell
python pegasus.py
```

### What to Enter
1. **Target Username**: Any username you want to investigate
2. **Choose Options**:
   - Telegram deep lookup (1=yes/0=no)
   - Name + Location search (1=yes/0=no)
   - Phone number lookup (1=yes/0=no)
   - View avatars (1=yes/0=no)
   - Open HTML report (1=yes/0=no)

## 📊 Output

All reports are saved in the `reports/` directory:

```
reports/
├── username_20251129_120530.json      # Complete data export
├── username_20251129_120530.html      # Visual report
└── avatars/
    ├── username_Instagram.jpg
    ├── username_Twitter.jpg
    └── username_Discord.png
```

### JSON Report Structure
```json
{
  "metadata": {
    "target": "username",
    "scan_date": "2025-11-29T12:05:30",
    "duration_seconds": 12.5,
    "detected_location": "Tashkent"
  },
  "results": {
    "Instagram": {
      "status": "FOUND",
      "url": "https://instagram.com/username",
      "avatar": "reports/avatars/username_Instagram.jpg"
    }
  },
  "statistics": {
    "found": 15,
    "total_scanned": 40,
    "detection_rate_percent": 37.5
  },
  "local_name_search": { ... },
  "phone_lookup": { ... }
}
```

## 🎯 Use Cases

### Social Engineering Investigation
```
1. Enter target username
2. View found accounts
3. Download avatars
4. Search nearby accounts by name + location
5. Cross-reference phone numbers
```

### Account Verification
```
1. Scan target username
2. Check avatar consistency across platforms
3. Verify similar accounts (find alternate accounts)
4. Generate HTML report for documentation
```

### Correlation Analysis
```
1. Scan multiple usernames
2. Tool automatically finds similar profiles
3. View account clusters
4. Identify connection patterns
```

## ⚙️ Configuration

### Platforms Scanned (40+ sites)
**Social Media**: Instagram, Twitter, TikTok, Facebook, Snapchat, Threads, Bluesky, Mastodon
**Professional**: LinkedIn, GitHub, GitLab
**Content**: YouTube, Medium, Dev.to, Twitch, SoundCloud, Flickr, Vimeo
**Community**: Reddit, Discord, Telegram
**Gaming**: Steam, Roblox
**Q&A**: Quora, HackerRank, AskFM
**Other**: Pinterest, Replit

### Performance Tuning
- Max Workers: 20 (HTTP threads)
- Timeout: 4 seconds per request
- Avatar Workers: 6 concurrent downloads
- Name Variants: 60 maximum candidates

## 🔒 Privacy & Legal

**⚠️ Important**: This tool is designed for:
- ✅ Personal security research
- ✅ Account verification
- ✅ Social engineering awareness training
- ✅ Digital identity verification

**❌ Do NOT use for**:
- Harassment, stalking, or doxxing
- Unauthorized profiling
- Privacy violations
- Illegal investigations

## 🛠️ Troubleshooting

### "Could not open avatars"
- Avatar files are still saved in `reports/avatars/`
- Open the folder manually to view them
- Use the HTML report instead

### "Connection timeout"
- Some platforms block rapid requests
- Run again later or check your internet
- Tool automatically retries with timeouts

### IP Geolocation failed
- Geolocation APIs may be rate-limited
- Manually enter location when prompted
- Tool continues without location data

## 📈 Statistics

- **Platforms**: 40+
- **Countries Supported**: Worldwide
- **Scan Speed**: ~3-5 sites/second
- **Avatar Download Success**: ~60-80%
- **Report Generation**: JSON + HTML

## 🌐 Language Support

- **UI Language**: Uzbek (O'zbekcha)
- **Reports**: Multilingual (JSON supports any language)
- **Easy to Translate**: All UI strings are in one place

## 📝 Version History

### v9.0 - Enterprise Edition
- ✨ IP-based geolocation
- ✨ Phone number lookup
- ✨ HTML report generation
- ✨ Avatar downloads
- ✨ Telegram deep analysis
- ✨ Name variant generation
- ✨ Similarity database

## 💡 Tips & Tricks

### Faster Scanning
- Use Standard mode (no Avatar downloads) for speed
- Disable Location search if IP is slow
- Run during off-peak hours for fewer timeouts

### Better Results
- Use real/verified usernames
- Cross-reference multiple platforms
- Check avatars for profile consistency
- Export HTML reports for sharing

### Organization
- Reports auto-save with timestamps
- Create folders for different investigations
- Keep HTML reports for archiving
- Backup JSON files for re-analysis

## 🎓 Educational Value

This tool demonstrates:
- Multi-threaded concurrent programming
- HTTP request handling & error recovery
- HTML parsing & data extraction
- JSON data structures
- API integration patterns
- Cross-platform compatibility

---

**NEOSEARCH v9.0** | Made for digital investigators, security researchers, and OSINT analysts
*"Know thy digital footprint"*
