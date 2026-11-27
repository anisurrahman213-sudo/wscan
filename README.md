# 🔍 WebScan Pro v15.0

> **Professional Web Application Penetration Testing Scanner**  
> Automated vulnerability detection with zero false positive validation

---

## 📋 Table of Contents
- [Features](#-features)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Usage](#-usage)
- [Modules](#-modules)
- [Output](#-output)
- [Optional Tools](#-optional-tools)
- [Legal Disclaimer](#-legal-disclaimer)

---

## ✨ Features

| Feature | Details |
|---|---|
| **False Positive Prevention** | Triple-confirmation, baseline checking, format validation |
| **SQLi Detection** | Error-based, Boolean-based, Time-based blind |
| **LFI Detection** | Real `/etc/passwd` format validation — no false flags |
| **CMDi Detection** | Actual command output extraction as proof |
| **SSRF Detection** | Response structure validation + internal data capture |
| **XSS Detection** | Reflected, Stored, DOM-based |
| **SSTI Detection** | 8 template engines (Jinja2, Twig, Freemarker...) |
| **Port Scanner** | 150+ ports with Nmap integration + banner grabbing |
| **WordPress Scan** | WPScan integration — plugins, themes, users, CVEs |
| **Subdomain Enum** | 5 sources: crt.sh, HackerTarget, Wayback, brute force, DNS |
| **SSL/TLS Check** | Certificate expiry, weak ciphers, HSTS |
| **Security Headers** | CSP, HSTS, X-Frame-Options, Referrer-Policy |
| **Tech Detection** | CMS, frameworks, server fingerprinting |
| **Report** | Professional HTML + JSON export |

---

## 📦 Requirements

```
Python 3.8+
requests
urllib3
beautifulsoup4
colorama
```

---

## 🔧 Installation

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/webscan-pro.git
cd webscan-pro

# Install dependencies
pip install -r requirements.txt

# Optional: Nmap (for advanced port scanning)
sudo apt install nmap          # Debian/Ubuntu
brew install nmap              # macOS

# Optional: WPScan (for WordPress scanning)
gem install wpscan
# WPScan API token (for CVE data): https://wpscan.com
```

**`requirements.txt`:**
```
requests>=2.31.0
urllib3>=2.0.0
beautifulsoup4>=4.12.0
colorama>=0.4.6
```

---

## 🚀 Usage

### Basic Scan
```bash
python3 webscan_pro.py http://target.com
```

### Full Scan with All Modules
```bash
python3 webscan_pro.py http://target.com --full
```

### Specific Modules Only
```bash
python3 webscan_pro.py http://target.com --only sqli,xss,lfi,cmdi
```

### With Nmap Port Scan
```bash
# Install nmap first, then run:
python3 webscan_pro.py http://target.com --only ports
```

### WordPress Target
```bash
# Install wpscan first (gem install wpscan)
python3 webscan_pro.py http://wordpress-site.com --full
# WPScan runs automatically when WordPress is detected
```

### Export Report
```bash
python3 webscan_pro.py http://target.com --output report.html
python3 webscan_pro.py http://target.com --output report.json
```

### Common Options
```
--full              Run all modules
--only MODULE,...   Run specific modules only
--threads N         Number of concurrent threads (default: 50)
--timeout N         Request timeout in seconds (default: 7)
--output FILE       Save report to file (.html or .json)
--verbose           Verbose output
--quiet             Minimal output
--rate N            Delay between requests in seconds
```

---

## 🧩 Modules

### Phase 1 — Reconnaissance
| Module | Flag | Description |
|---|---|---|
| DNS | `dns` | DNS records, zone transfer attempt |
| WHOIS | `whois` | Domain registration info |
| Subdomain | `subdomain` | Enumerate subdomains (5 sources) |
| Port Scan | `ports` | 150+ ports, Nmap integration |

### Phase 2 — Technology Detection
| Module | Flag | Description |
|---|---|---|
| Tech Detection | `tech` | CMS, frameworks, server info |
| WPScan | `wpscan` | WordPress plugins/themes/CVEs |
| SSL/TLS | `ssl` | Certificate & cipher analysis |
| Security Headers | `headers` | Missing security headers |

### Phase 3 — Vulnerability Scanning
| Module | Flag | Description |
|---|---|---|
| SQLi | `sqli` | SQL Injection (3 methods) |
| XSS | `xss` | Cross-Site Scripting |
| LFI | `lfi` | Local File Inclusion |
| CMDi | `cmdi` | Command Injection |
| SSRF | `ssrf` | Server-Side Request Forgery |
| SSTI | `ssti` | Server-Side Template Injection |
| CSRF | `csrf` | Cross-Site Request Forgery |
| CORS | `cors` | CORS misconfiguration |
| Open Redirect | `redirect` | Open redirect detection |
| Path Traversal | `traversal` | Directory traversal |

### Phase 4 — Advanced Checks
| Module | Flag | Description |
|---|---|---|
| Business Logic | `business` | Price manipulation, workflow bypass |
| Race Condition | `race` | Concurrent request attacks |
| Deserialization | `deserial` | Unsafe deserialization |
| Cache Poisoning | `cache` | Web cache poisoning |
| Mass Assignment | `mass` | Parameter pollution |
| HTTP Smuggling | `smuggling` | Request smuggling |

---

## 📄 Output

### HTML Report
Professional HTML report with:
- Executive summary
- Severity breakdown (Critical / High / Medium / Low / Info)
- Full evidence for each finding
- Remediation recommendations
- OWASP mapping, CWE, CVSS scores

### JSON Report
Machine-readable JSON for integration with other tools.

---

## 🛠️ Optional Tools

### Nmap Integration
Install `nmap` for real service detection with version fingerprinting.  
Without nmap: built-in Python socket scanner runs automatically.

```bash
sudo apt install nmap     # Linux
brew install nmap         # macOS
```

### WPScan Integration
Install `wpscan` for WordPress vulnerability scanning.  
Automatically activates when WordPress is detected.

```bash
gem install wpscan
export WP_API_TOKEN=your_token_here   # Optional: for CVE data
```

---

## ⚖️ Legal Disclaimer

> **This tool is for authorized security testing only.**
>
> - Only scan systems you **own** or have **written permission** to test
> - Unauthorized scanning is **illegal** in most countries
> - The developers assume **no liability** for misuse
> - Always obtain proper authorization before scanning
>
> **By using this tool, you agree to use it legally and ethically.**

---

## 🔒 Responsible Disclosure

If you discover a vulnerability using this tool, follow responsible disclosure:
1. Contact the system owner privately
2. Give them reasonable time to fix (90 days)
3. Do not publicly disclose until patched

---

*WebScan Pro v15.0 — Built for professional security researchers*
