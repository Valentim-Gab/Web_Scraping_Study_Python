<div align="center">

# Web Scraping Study (Python)

[Português](README.md) | English

A Python scraper that collects book names and prices, saves them as JSON and **sends a Windows notification when a price changes**.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Beautiful Soup](https://img.shields.io/badge/Beautiful_Soup-4B8BBE?style=for-the-badge&logoColor=white)

</div>

## About

Assignment 1 for the Data Analysis and Knowledge Extraction course. The target is the test site [books.toscrape.com](https://books.toscrape.com/), built for scraping practice.

## How it works

1. `connect_web` downloads the page with `urllib` (with a `User-Agent` header) and handles `HTTPError` and `URLError`.
2. Beautiful Soup finds the product cards; regular expressions validate the title and locate the price class.
3. `json_builder` builds the book list and, if a `data.json` already exists, compares it with the previous run. Each changed price triggers a notification. A price change is simulated on the first item to demonstrate the alert.
4. File, permission and JSON decoding errors also trigger notifications, via `win10toast`.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Python | Modular layout (`connection`, `utils`) |
| urllib | HTTP request and error handling |
| Beautiful Soup (bs4) | Parsing and navigating the HTML |
| Regex (`re`) | Validating elements and matching classes |
| json | Persistence and comparison between runs |
| win10toast | Native Windows notifications |

## Getting started

```bash
pip install beautifulsoup4 win10toast
python __main__.py
```

Notifications require Windows.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
