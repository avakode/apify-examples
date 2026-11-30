# How to get alerts when competitors change their ads

## Who this is for

You follow the ads of a few competitors and want one short list of what changed since the last look.

The Competitor Ads Monitor Actor reads the public ad libraries of Meta, Microsoft and Pinterest without login. It compares each advertiser with the list saved at the end of the last run and writes one record per difference, plus one summary record. The main part of this guide is the section about repeat runs.

## What you get in each record

Each change is one record. A missing value is `null`, and dates are ISO 8601 in UTC. The main fields:

| Field | What it holds |
|---|---|
| `change` | `added`, `removed`, or `summary` for the run summary record. |
| `platform`, `advertiser` | The library and the advertiser name as the library shows it. |
| `url`, `title`, `description` | The address of the ad, its headline and its text. |
| `destination_url`, `image_url`, `video_url` | Where the ad leads and the media links (Meta links expire after some days). |
| `started_at`, `detected_at` | The ad start date, when the library shows it, and when this run detected the change. |

The summary record also has `advertisers_checked`, `changes` and `message`.

## Run it in Apify Console

1. Sign in to [Apify Console](https://console.apify.com/), open https://apify.com/avakode/competitor-ads-monitor and click the button that opens the Actor in Console.
2. In the Input tab, **Facebook pages (Meta Ad Library)** takes page links or ids, one per line. **Pinterest advertiser names** takes exact names, because a partial name finds nothing. **Microsoft advertiser ids** takes numeric ids. Give at least one of the three.
3. Set **Maximum pages per advertiser** and **Maximum records**. Under Run options, set **Maximum cost per run**.
4. Start the run, then open the Output tab. The Overview view shows the main fields.

The example task watches one Facebook page and one Pinterest advertiser in France. The field for Microsoft advertiser ids is empty in it, and you can add Microsoft advertisers there. Open the example at https://apify.com/avakode/competitor-ads-monitor/examples/watch-competitor-ads-changes-meta-pinterest and replace the advertisers. Pricing is listed on the Actor page.

## Run the same job from Python

Install the client with `pip install apify-client` and put your Apify API token in the environment variable `APIFY_TOKEN`.

The input is the same JSON as in the example task. Save it as `input.json` in the folder of the script:

```json
{
  "metaPages": ["https://www.facebook.com/nike/"],
  "metaCountry": "ALL",
  "microsoftAdvertiserIds": [],
  "pinterestAdvertisers": ["Tabja"],
  "pinterestCountries": ["FR"],
  "maxPagesPerAdvertiser": 10,
  "reportExistingOnFirstRun": true,
  "monitorName": "example",
  "maxResults": 1000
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
run = client.actor("avakode/competitor-ads-monitor").call(run_input=run_input)
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())

print(f"{len(items)} records")
for item in items[:3]:
    print(item["change"], item["advertiser"], item["url"])

(here / "results.json").write_text(json.dumps(items, indent=2))
```

The script prints the number of records, shows three and saves all to `results.json`. A Node.js version is in the code example that comes with this guide.

## Repeat runs: how the monitor remembers

The saved list of each advertiser is kept in a named key-value store in your own Apify account.

**Monitor name.** Runs with the same **Monitor name** share this memory, and every change is reported to one of them alone. Give each task its own name when two tasks watch the same advertiser. Two runs with the same name cannot work at the same time: the second one stops with a message.

**The initial run.** With **Report current ads at the start** off, the initial run remembers the current ads of an advertiser and writes no change records, and the run summary is still written. With the box on, as in the example task, the current ads are written once as `added`.

**The second run.** Run the example again with the same Monitor name. It returns just the changes and the summary record. To see the changes alone, filter out the records where `change` is `summary`.

**Kinds of records.** `added`: the ad is new since the last run. `removed`: the ad was listed in the last run and is not any more; it is written when, and just when, the list was read to its end in both runs. `summary`: one per run.

**Per library.** Meta and Microsoft report `added` and, when the whole list was read, `removed`. Pinterest reports `added` and never `removed`: its date window moves with the calendar, and the site does not tell an ended ad from one that left the window.

**Schedule it.** Apify Console can start the Actor with a saved input at set times, as described at https://docs.apify.com/platform/schedules. Keep the same Monitor name in the schedule. The n8n template that comes with this guide uses the Monitor name `n8n`.

Changes are told apart from old ads after one read of the list got through without the library cutting it short. If the initial run was stopped in the middle of a list (for example by HTTP 429), the next run still just remembers what it sees. The same happens once after you raise **Maximum pages per advertiser** for a list that was not read to its end. The `SUMMARY` record in the key-value store says how many ads were remembered this way and why (`added_note`).

## Limits to keep in mind

- Meta shows about 30 ads per page load. A larger page gives the top of the list and reports `added`, never `removed`.
- Meta sometimes sends the Ad Library page without its list of ads. If it is still missing after another load, the run reports that Meta is temporarily unavailable, and the other libraries are still read.
- The Microsoft registry limit on requests is not constant, so a run can be stopped early. It then reports what it saw as `added`.
- A run without changes still costs the start fee, one check per advertiser and one summary record. When the maximum cost is reached, the run may end without a summary record.
- The terms of Meta and Pinterest forbid automated collection. Using this tool is your decision and your risk.
- When a list is not read to its end (a Meta page with more than about 30 ads, or a list longer than your page limit), `added` means new in the part that was read. An ad that was further down before and moved up into that part is reported as `added` too.
- If a run is killed while it writes a batch, the next run does not bring back the changes of that batch that never reached the dataset.
- If a library shows a login or verification page or answers 403 or 429, the Actor stops that library and does not try its other advertisers. Microsoft gets one paced retry after 429. The other libraries are still read.

If the site changed its format, open an issue from the Actor page.

## Links

- Actor page: https://apify.com/avakode/competitor-ads-monitor
- Example task: https://apify.com/avakode/competitor-ads-monitor/examples/watch-competitor-ads-changes-meta-pinterest
- Apify Console: https://console.apify.com/
- Schedules: https://docs.apify.com/platform/schedules
