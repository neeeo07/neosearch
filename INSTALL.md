# NEOSEARCH v9.0 - Advanced OSINT Intelligence Platform

> Multi-Platform Digital Footprint Analysis & Reconnaissance Tool

## 📋 Installation

```bash
git clone https://github.com/yourusername/neosearch.git
cd neosearch
python pegasus.py
```

## ⚡ Quick Start

Run the tool and follow the interactive prompts:

```bash
python pegasus.py
```

**Enter target username** and the tool will:
- ✅ Scan 40+ social media & professional platforms
- ✅ Detect active accounts in seconds
- ✅ Download profile images automatically
- ✅ Perform Telegram deep analysis
- ✅ Search by name and location
- ✅ Phone number reconnaissance
- ✅ Generate beautiful HTML reports

## 🎯 Features

### Multi-Platform Scanning
- 40+ platforms across 7 categories
- Concurrent scanning (20 workers)
- Real-time progress tracking
- Smart 404/200 detection

### Advanced Analysis
- **Telegram Deep Lookup**: Public HTML scrape + Bot API support
- **Name Variants**: 60+ username patterns (truncations, numbers, leet)
- **Location Detection**: IP-based geolocation with fallback APIs
- **Phone Lookup**: Service detection and platform search
- **Profile Correlation**: Similarity matching against known profiles

### Professional Reports
- JSON structured data
- Beautiful HTML reports with stats
- Profile image downloads
- Timestamped logging

## 🔧 Requirements

- Python 3.8+
- No external dependencies (stdlib only)
- Windows/macOS/Linux compatible

## 📊 Report Structure

Each scan generates:
```
reports/
├── USERNAME_YYYYMMDD_HHMMSS.json    (structured data)
├── USERNAME_YYYYMMDD_HHMMSS.html    (visual report)
└── avatars/
    └── username_Platform.jpg        (profile images)
```

## 🛡️ Ethical Use

This tool is designed for:
- ✅ Personal digital hygiene audits
- ✅ OSINT investigations (authorized)
- ✅ Security research
- ✅ Identity verification

Ensure you have proper authorization before investigating individuals.

## 📝 Documentation

- **START_HERE.txt** - Navigation guide
- **QUICKSTART.txt** - 5-minute walk-through
- **README.md** - This file
- **FEATURES.txt** - Detailed feature specs
- **CHANGES.txt** - Version history

## 🐛 Troubleshooting

**Avatar files won't open?**
- Check reports/avatars/ folder manually
- Ensure file permissions are correct

**Phone lookup not finding accounts?**
- Some platforms block phone number searches
- Try alternative phone formats

**Telegram info not retrieving?**
- Public scrape works without token
- Provide Bot Token for enhanced API access

## 📈 Performance

Typical scan results:
- **Platforms scanned**: 40
- **Average duration**: 8-15 seconds
- **Speed**: 3-5 req/s
- **Detection rate**: 30-80% (varies by username popularity)

## 📜 License

MIT License - See LICENSE file for details

## ⚠️ Disclaimer

This tool is provided for educational and authorized security research purposes only.
Users are responsible for ensuring their use complies with applicable laws and
terms of service of target platforms. Unauthorized access to systems is illegal.

---

**NEOSEARCH v9.0** - Enterprise OSINT Intelligence Platform
