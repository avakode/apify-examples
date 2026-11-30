# How to collect brand ads from Meta, Microsoft and Pinterest

## Who this is for

You want to see what a competitor or a client runs as ads without opening three ad libraries one by one, or to know which libraries show ads for a brand at all.

The Brand Ads All Libraries Actor takes brands or website domains and reads three libraries without any login: the Meta Ad Library (Facebook and Instagram ads), the Microsoft Advertising Ad Library (ads shown on Bing in the EU and EEA) and the Pinterest Ads Repository. It writes one record per ad, with the same fields whatever the source.

## What you get in each record

A missing value is `null`, and dates are ISO 8601. An ad that several brands match is written once.

| Field | What it holds |
|---|---|
| `platform` | The library: `meta`, `microsoft` or `pinterest`. |
| `brand` | The input line the ad was found for. |
| `advertiser` | The advertiser name as the library shows it. |
| `text` | Headline and body text, one line each. |
| `media` | Image and video links. |
| `first_seen`, `last_seen` | The start date and the end date. |
| `regions` | The countries of the ad. |
| `url` | The address of the ad in its library. For Microsoft it is the registry's API address of the ad. |
| `source_id` | The ad id in its library; with `platform` it is unique. |
| `list_complete` | `true` when the library showed no more ads for this brand than those read, `false` when the list was cut. |

The libraries differ:

- **Meta:** one page load per brand in a headless browser. `regions` is `null` when Meta gives none.
- **Microsoft:** a keyword search on the brand. The list gives text, advertiser and links, but no dates and no countries, so `first_seen`, `last_seen` and `regions` are `null`. The `url` is the registry's API address of the ad.
- **Pinterest:** a search by exact advertiser name in each country you list, for the last 7 days: EU countries, Brazil and Turkey.

## Run it in Apify Console

1. Sign in to [Apify Console](https://console.apify.com/), open https://apify.com/avakode/brand-ads-all-libraries and click the button that opens the Actor.
2. In the Input tab, the field **Brands or domains** takes one entry per line: a brand name or a website domain. A domain gives nothing on Pinterest.
3. **Libraries** chooses which libraries to read. The default is all three.
4. **Pinterest countries** takes two-letter country codes, such as FR and DE. It is needed when Pinterest is chosen.
5. **Maximum ads per brand and library** (default 30) and **Maximum results** (default 100) set the limits per brand and in total.
6. In Run options, **Maximum cost per run** sets a spending cap.
7. Start the run, then open the Output tab. The Overview view shows the main fields, and the records can be exported.

The example task reads two brands from all three libraries, with Pinterest in France and Germany. Open it at https://apify.com/avakode/brand-ads-all-libraries/examples/collect-brand-ads-from-three-ad-libraries and change the brands to your own. Pricing is listed on the Actor page.

## Run the same job from Python

Install the client with `pip install apify-client` and put your Apify API token in the environment variable `APIFY_TOKEN`, not in your code.

The input is the same as in the task. Save it as `input.json` in the folder of the script:

```json
{
  "brands": ["Allbirds", "Tabja"],
  "libraries": ["meta", "microsoft", "pinterest"],
  "countries": ["FR", "DE"],
  "maxAdsPerBrand": 30,
  "maxResults": 100
}
```

Then run this script:

```python
import json
import os
from pathlib import Path

from apify_client import ApifyClient

here = Path(__file__).resolve().parent
run_input = json.loads((here / "input.json").read_text())

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("avakode/brand-ads-all-libraries").call(run_input=run_input)
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())

print(f"{len(items)} records")
for item in items[:3]:
    print(item["platform"], item["advertiser"], item["url"])

(here / "results.json").write_text(json.dumps(items, indent=2))
```

The script prints the number of records, shows three and saves all to `results.json`. A Node.js version is in the code example that comes with this guide. See https://docs.apify.com/api/client/python.

## Repeat the job on a schedule

To watch a list of brands, run the same input again at set times. Apify Console can start the Actor with a saved input on a schedule, see https://docs.apify.com/platform/schedules. The n8n template that comes with this guide runs the Actor once a day and keeps the library, advertiser, text, start date and link of each ad.

There is no "new since the last run" mode: the libraries do not list ads from new to old, so every run reads the lists again.

## Limits to keep in mind

- **Meta:** about 30 ads per brand and page load. The Actor does not scroll for more, so for a large advertiser you get the top of the list, not the whole list. Raising Maximum ads per brand and library does not change this. `list_complete` tells you whether Meta said there were more. A brand name is a keyword search, so ads may come from other advertisers whose text mentions the word. A domain keeps the ads that link to it.
- **Meta sometimes** sends no list of ads, or a page that is not the Ad Library. The Actor loads such a page again, at most three times per address. If the list is still missing, the run says that Meta is temporarily unavailable; repeat it later. If the Ad Library page itself came twice without its list and without a sign that Meta was still sending it, the run reports a changed format.
- **Microsoft:** EU and EEA ads, 24 ads per request. The library limits how often it answers, and the limit varies from day to day. The Microsoft part of a run may end early; the ads already written stay.
- **Pinterest:** exact advertiser names, 29 countries, the last 7 days. The repository repeats ads between pages and has no date order, so the Actor drops repeats and ends a country when a page brings nothing new.
- If one library refuses, limits requests or changes its format, the run says so in the log and the status line, leaves that library out and goes on with the others. It does not bypass protection. The run fails when no library gave an ad and at least one failed.
- The Actor waits between requests to each site, so a long list of brands takes minutes.
- A brand with no ads costs nothing; the charge is per ad record, plus a start fee per run.
- The terms of Meta and Pinterest forbid automated collection. You are responsible for how you use this Actor and its results.

If a library changed its format, open an issue from the Actor page with the run link.

## Links

- Actor page: https://apify.com/avakode/brand-ads-all-libraries
- Example task: https://apify.com/avakode/brand-ads-all-libraries/examples/collect-brand-ads-from-three-ad-libraries
- Apify Console: https://console.apify.com/
- Schedules: https://docs.apify.com/platform/schedules
