<div align="center">

# WEB HUNTER

**Python-based Web Reconnaissance Tool**

*DNS enumeration · SSL analysis · IP lookup · Security assessment*

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Tkinter](https://img.shields.io/badge/GUI-Tkinter-FF6F00?style=for-the-badge&logo=python&logoColor=white)]()
[![Security](https://img.shields.io/badge/Security-Reconnaissance-F44336?style=for-the-badge)]()
[![Platform](https://img.shields.io/badge/Platform-Desktop-607D8B?style=for-the-badge)]()

</div>

---

## Overview

WEB HUNTER is a desktop **web reconnaissance tool** built with Python and Tkinter. It provides a clean GUI for performing DNS enumeration, SSL certificate analysis, IP lookups, and WHOIS queries — streamlining the early stages of security assessments without requiring a terminal.

> Built as part of a cybersecurity toolkit project (Mar – May 2023)

---

## Architecture

```mermaid
flowchart TD
    User([User]) --> UI[Tkinter GUI]
    UI --> E[Engine]
    E --> S[Scanner]
    S --> DNS[DNS Enumeration<br/>A · MX · NS · TXT · CNAME]
    S --> SSL[SSL Certificate<br/>Issuer · Expiry · SANs]
    S --> IP[IP / WHOIS<br/>Geolocation · Registrar]
    E --> R[Result Renderer]
    R --> X[Export Module]
    X --> CSV[CSV Report]
    R --> UI

    style UI fill:#FF6F00,color:#fff,stroke:none
    style E fill:#3776AB,color:#fff,stroke:none
    style DNS fill:#00BCD4,color:#fff,stroke:none
    style SSL fill:#4CAF50,color:#fff,stroke:none
    style IP fill:#9C27B0,color:#fff,stroke:none
```

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-FF6F00?style=flat-square)
![dnspython](https://img.shields.io/badge/dnspython-DNS-00BCD4?style=flat-square)
![ssl](https://img.shields.io/badge/ssl-Certificate_Analysis-4CAF50?style=flat-square)
![socket](https://img.shields.io/badge/socket-Networking-9C27B0?style=flat-square)
![Figma](https://img.shields.io/badge/Figma-Design-F24E1E?style=flat-square&logo=figma&logoColor=white)

---

## Project Structure

```
WEB-HUNTER/
├── ENGINE/
│   ├── engine.py           # Core orchestration layer
│   ├── scanner.py          # DNS, SSL, IP scanning logic
│   ├── initializer.py      # Startup & configuration
│   ├── render_results.py   # Result formatting
│   └── export.py           # CSV export
├── UI/
│   ├── UI_handler.py       # Main Tkinter window
│   ├── ScrollableHomeFrame.py
│   ├── ScrollableAboutFrame.py
│   ├── ProgressHandler.py
│   └── images/             # UI icons and assets
└── main.py
```

---

## Features

- **DNS Enumeration** — query A, MX, NS, CNAME, and TXT records for any domain
- **SSL Certificate Analysis** — inspect issuer, expiry date, SANs, and chain details
- **IP & WHOIS Lookup** — retrieve geolocation and registrar information
- **Export Reports** — save scan results to CSV with one click
- **No-terminal GUI** — clean Tkinter desktop interface with light/dark icon support

---

## Getting Started

```bash
git clone https://github.com/sundeep-dayalan/WEB-HUNTER.git
cd WEB-HUNTER
pip install -r requirements.txt
python main.py
```

---

## Author

**Sundeep Dayalan** · [Portfolio](https://sundeepdayalan.in) · [LinkedIn](https://linkedin.com/in/sundeep-dayalan)
