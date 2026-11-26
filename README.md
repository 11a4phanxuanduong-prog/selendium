# 🕸️ Web Scraping with Selenium: Wikipedia Painters Dataset

Practice project in **browser automation and web scraping** with Selenium.

## 📖 What it does
- Visits Wikipedia's *List of painters by name* pages from **A to Z** automatically.
- Finds the right list elements, collects each painter's link and opens the detail pages.
- Extracts structured fields (**name, birth, death, nationality**) with regex and stores them in a pandas DataFrame.
- Exports the result to Excel (`Painters.xlsx`).

## 📁 Files
| File | Content |
|---|---|
| `bai 0.py` – `bài 4.py` | Selenium basics: opening pages, locating elements, reading text |
| `bài 5.py` | Crawling painter lists A → Z |
| `bai 6.py` | Full pipeline: collect links → scrape details → build DataFrame |
| `Painters.xlsx` | Scraped output |

## 🛠 Tech Stack
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Selenium](https://img.shields.io/badge/-selenium-%43B02A?style=for-the-badge&logo=selenium&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

```bash
pip install selenium pandas openpyxl
python "bai 6.py"
```
