# OSINT-02 | Axe Edition 🔍

Open Source Intelligence Tool — Python 3 | Kali Linux / Any Linux Terminal

## Modules
| # | Module | Description |
|---|--------|-------------|
| 1 | IP Lookup | Geolocation, ISP, Proxy detection |
| 2 | WHOIS | Domain registration & ownership info |
| 3 | DNS Enum | Record types + mini subdomain scan |
| 4 | Username Search | 20+ platforms simultaneously |
| 5 | Email Header Analysis | Hop trace, IP extraction |
| 6 | Port Scanner | Common ports or custom range |
| 7 | My IP Info | Your public IP details |

## Quick Start (Kali Linux)

```bash
# 1. Clone / create project folder
mkdir osint-02 && cd osint-02

# 2. Copy osint.py here, then run:
python3 osint.py

# Dependencies auto-install on first run
# Manual install (optional):
pip3 install requests colorama python-whois dnspython
```

## Notes
- Use only on systems you own or have permission to test
- All reports saved as JSON in the current directory
- No API key required (uses free public APIs)
