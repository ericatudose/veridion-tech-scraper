# Website Technologies Scraper

A tool that detects which technologies a website uses (CMS, analytics, CDN, JS libraries, etc.)
and gives the evidence for every detection.

## How to run
```bash
pip install -r requirements.txt
git clone --depth 1 https://github.com/enthec/webappanalyzer.git   # detection rules
python main.py      # downloads homepages + headers into pages/
python detect.py    # detects technologies -> output.jsonon-tech-scraper