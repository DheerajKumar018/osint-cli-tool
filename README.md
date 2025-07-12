# osint-cli-tool
# OSINTZ - Unified OSINT CLI Tool

[![Python Version](https://img.shields.io/badge/python-3.6%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## Overview

**OSINTZ** is a powerful, modular command-line interface (CLI) tool designed to streamline Open Source Intelligence (OSINT) investigations. It integrates multiple OSINT functionalities into a single unified interface, enabling security professionals, researchers, and analysts to perform web scraping, metadata extraction, IP lookups, network analysis, and contact information parsing efficiently.

---

## Features

- **Website Scraping:** Extract titles and links from any URL.
- **EXIF Metadata Extraction:** Retrieve metadata from image files.
- **IP Address Lookup:** Perform detailed IP WHOIS and RDAP queries.
- **Network Analysis:** Analyze network data from edge list files.
- **Contact Info Analysis:** Parse and analyze phone numbers, emails, and other contact details using PyWhat.

---

## Installation

### Prerequisites

- Python 3.6 or higher
- Git (for cloning the repository)

### Clone the repository

```bash
git clone https://github.com/DheerajKumar018/osint-cli-tool.git
```
Create and activate a virtual environment (recommended)

```bash
python3 -m venv venv
source venv/bin/activate
```
Install dependencies
```bash
pip install -r requirements.txt
```
Usage
Run the CLI tool with the following commands:
```bash
python osint_cli.py <command> [arguments]
```
   Project Structure
OSINTZ/
├── osint_cli.py            # Main CLI entry point
├── scraper.py              # Website scraping module
├── metadata.py             # EXIF metadata extraction module
├── ip_lookup.py            # IP lookup module
├── network_analysis.py     # Network analysis module
├── pywhat_integration.py   # Contact info analysis module
├── requirements.txt        # Python dependencies
├── .gitignore              # Git ignore rules
└── README.md               # Project documentation

Available commands
| Command   | Description                          | Arguments                  |
|-----------|------------------------------------|----------------------------|
| `scrape`  | Scrape a website                   | URL to scrape              |
| `exif`    | Extract EXIF metadata from image  | Path to image file         |
| `iplookup`| Lookup IP address information     | IP address                 |
| `network` | Analyze network data from file    | Path to edge list file     |
| `pywhat`  | Analyze contact information       | Text containing contact info|
