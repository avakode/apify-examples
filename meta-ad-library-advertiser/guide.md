# How to read the ads a Facebook page runs in the Meta Ad Library

## Who this is for

You want to see which ads a brand runs now, without copying each ad by hand.

The Meta Ad Library Advertiser Actor opens the public Meta Ad Library for each page you name, as an anonymous visitor, and returns one record per ad. The limit comes up front: it reads the list the page shows when opened, about 30 ads per page. For a large advertiser this is the top of the list.

## What you get in each record

The dataset holds `ad` records, one per ad, and one `summary` record per input line. A missing value is `null`; dates are ISO 8601 in UTC. Main fields:

| Field | What it holds |
|---|---|
| `source_id`, `url`, `page_name` | The ad ID, its link and the advertiser page. |
| `is_active`, `status`, `start_at`, `end_at` | Whether the ad runs now, and its start and end days. |
| `platforms`, `display_format` | Where the ad runs and its format, such as `IMAGE` or `VIDEO`. |
| `body_text`, `title`, `caption` | The ad texts. |
| `link_url`, `cta_text` | The landing page and the call to action. |
| `image_urls`, `video_urls`, `cards` | Media links (they expire after some days) and carousel cards. |
| `change` | `added` or `removed` with "only changes", otherwise `null`. |

A summary record names your input, `ads_shown`, `ads_total` and `list_complete`. An input with no ads still gives its summary. To keep just the ads, filter on `record_type` equal to `ad`.

## Run it in Apify Console

1. Sign in to [Apify Console](https://console.apify.com/), open https://apify.com/avakode/meta-ad-library-advertiser and open the Actor in Console.
2. In the Input tab, **Pages** takes one entry per line: a page link, a numeric page id or an Ad Library advertiser link.
3. Set **Country** to a two-letter code such as `US`, or leave `ALL`. **Status**, **Media type** and the dates narrow the search.
4. Set **Maximum ads per page** (0 means all the page shows) and **Maximum records** (ads and summaries).
5. To limit the cost, set Maximum cost per run in Run options.
6. Start the run and open its Output tab. The records can be exported.

The example task reads the ads one page runs now. Open it at https://apify.com/avakode/meta-ad-library-advertiser/examples/read-ads-of-facebook-page-meta-ad-library and change the page.

If a page link is not recognised, give the numeric page id (Page transparency, then Page ID).

Pricing is listed on the Actor page.

## Run the same job from Python

Install the client with `pip install apify-client` and set your Apify API token in `APIFY_TOKEN`. Save the input of the example task as `input.json` next to the script:

```json
{
  "pages": ["https://www.facebook.com/nike/"],
  "onlyChanges": false,
  "country": "ALL",
  "adType": "all",
  "activeStatus": "active",
  "mediaType": "all",
  "startDate": "",
  "endDate": "",
  "maxResultsPerPage": 0,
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
run = client.actor("avakode/meta-ad-library-advertiser").call(run_input=run_input)
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())

print(f"{len(items)} records")
for item in items[:3]:
    print(item["record_type"], item["page_name"], item["start_at"], item["url"])

(here / "results.json").write_text(json.dumps(items, indent=2))
```

The script prints the record count, shows three and saves all to `results.json`. A Node.js version comes with this guide.

## Repeat the job on a schedule, and see only changes

To follow a brand, run the same input on a schedule (https://docs.apify.com/platform/schedules). The n8n template that comes with this guide runs the Actor daily.

The field **Only changes since the last run** (`onlyChanges`) changes what a repeat run writes. The Actor remembers the ads of each page, per filter set. The next run writes new ads, marked `added`, and gone ads, marked `removed`. Added ads are reported for every page. The summary of each page is written on every run.

Two rules apply to `removed`:

- Removed ads are reported when Meta said there were no more pages both last time and now, usually pages with 30 ads or fewer, the new list is not empty, and neither the ad nor its group of identical ads is on the page any more. If Meta shows another ad of the same group, nothing is reported.
- For larger pages, added ads are reported, with one line in the log saying why.

Two such runs with the same pages and filters cannot work together: the second stops with a message. Runs with different inputs on the same page are not stopped, but may report the same change twice. A changed filter starts a new history.

## Limits to keep in mind

- About 30 ads per input, no scrolling. For large advertisers you get the top of the list and `list_complete` is `false`. Narrow the search with country, status, media type or dates.
- Meta sometimes sends the page without its list of ads, or a page that is not the Ad Library. An address is loaded at most three times per run. If the list is still missing, the run reports that Meta is unavailable: repeat it later.
- Sometimes Meta returns an empty list for a page that has ads. The Actor loads it once more. If it is empty again, one control search per run checks whether Meta serves empty lists to this server. If it does, the run stops and the page is not charged.
- A page is charged once per run when it was read, with or without ads, but not when Meta refuses it or is unavailable, or for an input that cannot be found. Each record, summaries included, is a paid result.
- A line that is not a page link or page id is skipped with a warning. If every input is skipped, the run ends with no records and no error.
- If Meta shows a login or verification page, the Actor stops at that input and does not get around it. Earlier records stay in the dataset.
- The Actor collects what the public Ad Library shows to an anonymous visitor; reach and demographic breakdowns of EU ads are not collected.
- Pages are read one at a time.

If the page format changes, the Actor needs an update: open an issue from the Actor page.

## Links

- Actor page: https://apify.com/avakode/meta-ad-library-advertiser
- Example task, ads running now: https://apify.com/avakode/meta-ad-library-advertiser/examples/read-ads-of-facebook-page-meta-ad-library
- Example task, stopped ads: https://apify.com/avakode/meta-ad-library-advertiser/examples/review-stopped-ads-of-facebook-page-meta-ad-library
