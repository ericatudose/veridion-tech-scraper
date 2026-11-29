# Website Technologies Scraper

A tool that detects which technologies a website uses (CMS, analytics, CDN, JS libraries, etc.)
and gives the evidence for every detection.

## How to run

```bash
pip install -r requirements.txt
git clone --depth 1 https://github.com/enthec/webappanalyzer.git   # detection rules
python main.py      # downloads homepages + headers into pages/
python detect.py    # detects technologies -> output.json
```

## Approach

1. **Download** (`main.py`) – for each of the 200 domains I fetch the homepage (https, fallback to http)
   and save the HTML, the HTTP headers and the cookies. Failed domains go to `erori.json`.
2. **Rules** – two sources:
   - `signatures.json`: my own rules, built by inspecting pages manually and with `explore.py`;
   - the open-source Wappalyzer rules ([enthec/webappanalyzer](https://github.com/enthec/webappanalyzer), GPL-3.0).
3. **Detection** (`detect.py`) – for each site I extract 5 sources: HTML, `<script src>` URLs,
   headers, cookies and `<meta>` tags. Each rule is checked against them; the first match becomes the
   **evidence** saved next to the technology. Then I add implied technologies (e.g. WooCommerce → WordPress).
4. **Output** – `output.json`: one entry per domain with `name` + `evidence` for every technology.

## Results

| | |
|---|---|
| Domains | 200 (182 downloaded, 18 failed) |
| Detections | 1311 |
| Distinct technologies | 206 |
| Downloaded sites with 0 detections | 1 |

Progress: 19 manual rules → 445 detections; + rules from `explore.py` → 541; + Wappalyzer rules → 1343;
after removing false positives and duplicates → 1311 (fewer, but cleaner).

## Validation

I compared my output with the Wappalyzer browser extension on several sites:

- **3dwealthadvisory.com (WordPress):** 12 of 14 found. I also found Koko Analytics and Font Awesome
  (loaded from `use.fontawesome.com`), which the extension missed – both with clear evidence.
- **trs-energycontrol.de (Wix):** only 4 of 12, because Wix loads almost everything with JavaScript.
- Bugs found this way and fixed:
  - Open Graph was never detected – I only read `<meta name>`, not `<meta property>`.
  - **False positive:** the Wappalyzer rule "WebsiteBuilder" matched `Wix.com Website Builder`. Excluded.
  - Generic rules (e.g. any text containing `fontawesome`) were made more specific.
  - Duplicates from different names for the same technology (CoBlocks / GoDaddy CoBlocks) unified.

## Debate questions

### 1. Main issues and how I would fix them

- **Anti-bot protection:** gogroupauto.com and howellmotors.com return 403 from Akamai Bot Manager.
  In a browser, the extension finds 34 technologies on howellmotors.com; I only see Akamai (from the
  `Server` header). Fix: a headless browser (Playwright), with realistic headers and retries.
- **JavaScript-rendered sites:** Wix and similar sites, plus JS redirects (cmc01village.com only contains
  `window.location.href="/lander"`, a parked domain). I skip Wappalyzer's `js` and `dom` rules because
  they need a running page. Fix: headless browser for sites with little HTML.
- **Only the homepage:** some technologies appear only on other pages (checkout, blog).
- **False positives from broad rules:** fix with a list of verified exclusions and more specific patterns,
  and by preferring evidence from script URLs/headers over free text.

### 2. Scaling to millions of domains in 1–2 months

1,000,000 domains in 30 days ≈ 0.4 domains/second per million, so the work is mostly waiting on the network.

- Split into two stages: **download** (I/O-heavy, async with many concurrent requests) and **detection**
  (CPU-heavy, parallel processes). Connect them with a queue (e.g. SQS / Kafka).
- Many workers on several machines; store raw pages in object storage (S3) so detection can be re-run
  when rules change, without downloading again.
- Headless browser only for the sites that need it (blocked or almost-empty HTML), because it is ~10–50× slower.
- Rate limiting per domain/IP, retries, timeouts; results in a database.

### 3. Discovering new technologies

- `explore.py` counts the external script domains across all sites. Frequent domains without a rule are
  candidates for new technologies – this is how I found Wix, Squarespace, Sentry and Webflow.
- The same can be done for cookie names, header names and `meta generator` values.
- At scale: rank unknown script domains by how many sites use them and review the top ones regularly.

## Files

| File | Purpose |
|---|---|
| `main.py` | downloads pages, headers, cookies |
| `detect.py` | detection engine → `results.json`, `output.json` |
| `signatures.json` | my own rules |
| `explore.py` | finds frequent unknown script domains |
| `erori.json` | domains that could not be downloaded |