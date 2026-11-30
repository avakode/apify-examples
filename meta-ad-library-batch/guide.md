# How to collect Meta ads of many brands in one table

## Who this is for

You follow the ads of several brands and do not want to open the Meta Ad Library for each.

The Meta Ad Library Scraper Actor takes a list of brand names, website domains and Facebook pages. It opens the Ad Library page of each line as an anonymous visitor, with one set of filters, and writes one dataset. The limit up front: each line gives about 30 ads, the list the page shows when opened; for a large advertiser, the top of the list.

## What you get in each record

The dataset holds `ad` records (one ad) and `summary` records (one for each line of your list), told apart by `record_type`. A missing value is `null`, and dates are ISO 8601 in UTC.

| Field | What it holds |
|---|---|
| `record_type`, `input`, `input_type` | `ad` or `summary`, your line, and how the line was read: `brand`, `domain`, `page` or `url`. |
| `source_id`, `url` | The Ad Library ID of the ad and its address. |
| `page_name`, `body_text`, `title`, `link_url`, `cta_text` | The advertiser, the ad texts, the landing page and the call to action. |
| `status`, `start_at`, `platforms`, `display_format` | Whether the ad runs now, its start day, where it is shown and its format. |
| `image_urls`, `video_urls`, `cards` | Media links and carousel or catalogue cards. The links expire, so download the files soon. |
| `list_complete` | `true` when Meta said there are no more pages of results, `false` when the page showed just the top of a longer list or did not say. |
| `ads_shown`, `ads_total` | Summary records: how many ads the page showed, and the result count it shows, if any. |

An input with no ads still gives its summary record, so you can tell "no ads" from "not checked". To keep just the ads, filter on `record_type` equal to `ad`.

## Run it in Apify Console

1. Sign in to [Apify Console](https://console.apify.com/) and open https://apify.com/avakode/meta-ad-library-batch.
2. In the Input tab, the field **Brands, pages or domains** takes one line per target. A brand name is a keyword search. A website domain gives a keyword search kept to ads that link to that domain. A Facebook page link or page id gives the advertiser view of that page. An Ad Library link is opened as it is. Put `brand:`, `page:` or `domain:` in front of a line to force its reading.
3. Set **Country** to a code such as `US`, or to `ALL`.
4. Set **Status**, **Ad type**, **Media type**, **Exact phrase** and the dates **Shown from** and **Shown until** (`YYYY-MM-DD`) to narrow the search.
5. Set **Maximum ads per input**, from 0 to 30 (the default is 30; 0 means all the page shows), and **Maximum records**, the total after which the run stops. Ads and summary records both count.
6. Optionally set **Maximum cost per run** in Run options.
7. Start the run, then open the Output tab of the run. The Overview view shows the main fields, and the records can be exported.

The example task has three lines (a brand, a domain, a page link). Open it at https://apify.com/avakode/meta-ad-library-batch/examples/collect-ads-of-brands-and-domains-meta-ad-library and change the list. Pricing is on the Actor page.

## Run the same job from Python

Install the client with `pip install apify-client` and put your Apify API token in the environment variable `APIFY_TOKEN`.

The input is the same as in the example task. Save it as `input.json` next to the script:

```json
{
  "inputs": ["Allbirds", "glossier.com", "https://www.facebook.com/nike/"],
  "country": "US",
  "adType": "all",
  "activeStatus": "active",
  "mediaType": "all",
  "exactPhrase": false,
  "startDate": "",
  "endDate": "",
  "maxResultsPerInput": 30,
  "maxResults": 300
}
```

Then run:

```python
import json
import os
from pathlib import Path

from apify_client import ApifyClient

here = Path(__file__).resolve().parent
run_input = json.loads((here / "input.json").read_text())

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("avakode/meta-ad-library-batch").call(run_input=run_input)
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())

print(f"{len(items)} records")
for item in items[:3]:
    print(item["record_type"], item["input"], item["page_name"], item["url"])

(here / "results.json").write_text(json.dumps(items, indent=2))
```

The script prints the record count, shows three and saves all to `results.json`. A Node.js version is in the code example that comes with this guide. See https://docs.apify.com/api/client/python.

## Repeat the job on a schedule

To snapshot the same brands every week, run the same input on a schedule, as described at https://docs.apify.com/platform/schedules. The n8n template that comes with this guide runs the Actor daily and keeps five main fields.

This Actor has no mode for new ads: each run returns what the Ad Library shows at that moment, so compare two runs yourself by `source_id`.

## Limits to keep in mind

- About 30 ads per input: one page load for each input, no scrolling. For large advertisers and broad searches you get the top of the list, and `list_complete` is `false`. Narrow the search with filters. A few more records are possible, because one result of the page can hold several ads.
- A domain line keeps the ads among the roughly 30 shown that link to the domain, so it may give few.
- A page link is turned into a page id through an Ad Library name search, which works when the ads of the page are among the top results for its name. If not, give the numeric page id (Page transparency, Page ID).
- One address is loaded at most three times in a run. Sometimes Meta sends a page without its list of ads, or a page that is not the Ad Library. The Actor loads it once more. If the list is still missing, the run reports that Meta is temporarily unavailable, and you can repeat it later.
- Sometimes Meta returns an empty ad list for a page that has ads. An empty list is loaded once more. If it is empty again, the Actor makes one control search per run to see whether Meta serves empty lists to this server. If it does, the run stops and that page is not charged.
- A line that cannot be read is skipped with a warning. If every line is skipped, the run ends without an error and without records.
- If Meta shows a login or verification page, the Actor stops at that input and does not get around it. What was collected before stays.
- Each record, summary records included, is a paid result. Each input whose page was read is charged once, with or without ads; an input given twice is charged once. There is no charge when Meta refuses the page or is unavailable, for an input that cannot be found, or for the extra load that turns a page link into a page id. A small start fee per run is also charged. When Maximum cost per run is reached, the run stops cleanly.

If the site format changes, open an issue from the Actor page.

## Links

- Actor page: https://apify.com/avakode/meta-ad-library-batch
- Example task: https://apify.com/avakode/meta-ad-library-batch/examples/collect-ads-of-brands-and-domains-meta-ad-library
- Apify Console: https://console.apify.com/
- Schedules: https://docs.apify.com/platform/schedules
