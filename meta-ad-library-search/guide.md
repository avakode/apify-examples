# How to find ads for a keyword in the Meta Ad Library

## Who this is for

You want to see which ads run for a keyword in a market, and who runs them.

The Facebook Ad Library Scraper Actor opens the public Ad Library search page for each search term, as an anonymous visitor would, and returns one record per ad. It needs no login, no Meta developer token and no cookies. The limit comes up front: about 30 ads per search, the list the page shows when it is opened, which for broad searches is the top of the list, not every ad.

## What you get in each record

The dataset holds two kinds of records, told apart by `record_type`: `ad` is one ad, and `summary` is written once for each input. A missing value is `null`, and dates are ISO 8601 in UTC. The main fields:

| Field | What it holds |
|---|---|
| `source_id`, `url` | The Ad Library ID of the ad and its link. |
| `page_name`, `page_url` | The advertiser page. |
| `status`, `start_at`, `end_at` | `ACTIVE` or `INACTIVE`, and the days the ad started and ended. |
| `platforms`, `display_format` | Where the ad is shown, and its format. |
| `body_text`, `title`, `link_url`, `cta_text` | The ad texts, the landing page and the call to action. |
| `spend`, `impressions` | Ranges as the Ad Library shows them, for political and issue ads (empty for others). |
| `list_complete` | `true` when Meta said there are no more pages of results, `false` when the page showed the top of a longer list or did not say. |
| `ads_shown`, `ads_total` | Summary records: ads the page showed, and the result count the page displays, if any. |

Pictures and videos are not downloaded. The links are signed by Meta and expire after some days. An input with no ads still gives its summary, so you can tell "no ads" from "not checked". To get ads alone, filter on `record_type` equal to `ad`.

## Run it in Apify Console

1. Open https://apify.com/avakode/meta-ad-library-search and click the button that opens the Actor in Console.
2. In the Input tab, **Search terms** takes one term per line, each a separate search. **Ad Library links** is optional: copied links keep their own filters.
3. Set **Country** (a two-letter code such as `US`, or `ALL`), **Ad type**, **Status** and **Media type**. **Exact phrase** matches the term as a phrase. **Shown from** and **Shown until** take dates as `YYYY-MM-DD`.
4. Set **Maximum ads per search**, from 0 to 30, where 0 means all the page shows, and **Maximum records**, the total after which the run stops. Ads and summaries both count. The default is 100.
5. To cap spending, open Run options and set Maximum cost per run. Pricing is listed on the Actor page.
6. Start the run, then open the Output tab. The Overview view shows the main fields.

Two example tasks: ads for a keyword at https://apify.com/avakode/meta-ad-library-search/examples/find-running-shoe-ads-meta-ad-library and video ads for another term at https://apify.com/avakode/meta-ad-library-search/examples/collect-meal-kit-video-ads-meta-ad-library. Change the words to your own.

## Run the same job from Python

Install the client with `pip install apify-client` and put your Apify API token in the environment variable `APIFY_TOKEN`. The input is the same JSON as in the example task for a keyword above. Save it as `input.json` in the folder of the script:

```json
{
  "queries": ["running shoes"],
  "libraryUrls": [],
  "country": "US",
  "adType": "all",
  "activeStatus": "active",
  "mediaType": "all",
  "exactPhrase": false,
  "startDate": "",
  "endDate": "",
  "maxResultsPerQuery": 0,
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
run = client.actor("avakode/meta-ad-library-search").call(run_input=run_input)
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())

print(f"{len(items)} records")
for item in items[:3]:
    print(item["record_type"], item["page_name"], item["url"])

(here / "results.json").write_text(json.dumps(items, indent=2))
```

The script prints the number of records, shows three and saves all to `results.json`. One search term gives up to about 30 ad records and one summary record. A Node.js version is in the code example that comes with this guide.

## Repeat the job on a schedule

To watch a keyword over time, start the Actor with a saved input at set times, as described at https://docs.apify.com/platform/schedules. The n8n template that comes with this guide does this once a day and keeps the main fields of each record. Each run gives the list the page shows at that moment.

## Limits to keep in mind

- About 30 ads per input: one page load per input, no scrolling. An address is loaded at most three times per run. One result can hold several ads, so a few more records are possible.
- For large advertisers and broad searches you get the top of the list, and `list_complete` is `false`. Narrow the search with country, status, media type or dates to see other ads.
- Reach and demographic breakdowns of EU ads are not collected.
- Meta sometimes sends the page without its ad list, or an empty list for a page that has ads. If repeated loads do not help, the run reports that Meta is temporarily unavailable, and you can repeat it later. When empty lists keep coming, one control search per run checks whether Meta serves empty lists to this server; if it does, the run stops and the page is not charged.
- Each record, ads and summaries alike, is a paid result, and each search term or link whose page was read is a paid check, with or without ads. A search is not charged as a check when Meta refuses the page or is unavailable, or when the input cannot be found.
- A line that is not an Ad Library link is skipped with a warning; if all are skipped, the run ends with no records and no error.
- If Meta shows a login or verification page, the Actor stops at that input and does not get around the page. What was collected before stays in the dataset. If the page no longer has the list the Actor reads, open an issue from the Actor page.

## Links

- Actor page: https://apify.com/avakode/meta-ad-library-search
- Apify Console: https://console.apify.com/
