# Facebook page ads every day

## Name

Facebook page ads every day

## Description

This template starts once a day, runs the Meta Ad Library Advertiser Actor for one Facebook page and keeps the main fields of every record: the record type, the page name, the ad text, the start date and the link. The Actor reads the list the public Meta Ad Library page shows when opened, about 30 ads per page, so for a large advertiser you get the top of the list. The records include one summary per page. The synchronous request waits up to 300 seconds; if a run is longer, reduce the input (fewer pages).

## Setup

1. Import `n8n-workflow.json` into n8n.
2. Create a credential of type Header Auth. Set the name to `Authorization` and the value to `Bearer <token>`, where `<token>` is your Apify API token. Choose this credential in the node "Run the Actor".
3. Run the workflow once by hand and check the output of the last node.

The workflow file has no credentials in it, so you must add your own.

## What to change

- Page, country, status and limits: edit the JSON body of the node "Run the Actor". The body holds one page. To get just the ads added or removed since the last run, set `onlyChanges` to `true` and keep the same pages and filters in each run. Runs with different inputs that watch the same page are not stopped, but may report the same change twice.
- Schedule: edit the node "Every day".
- Fields to keep: edit the node "Keep main fields". Other fields of the record are `source_id`, `page_id`, `status`, `platforms`, `display_format`, `title`, `link_url`, `cta_text`, `image_urls`, `video_urls`, `list_complete`, `ads_shown` and `change`.
- Pricing is listed on the Actor page: https://apify.com/avakode/meta-ad-library-advertiser
