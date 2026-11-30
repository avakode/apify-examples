# Meta Ad Library ads for a keyword every day

## Name

Meta Ad Library ads for a keyword every day

## Description

This template starts once a day, runs the Facebook Ad Library Scraper Actor for one search term and keeps five main fields of each record: advertiser, ad text, landing page, start date and link. The Actor reads the public Ad Library search page as an anonymous visitor does and returns about 30 ads per search, the top of the list for broad searches, plus one summary record per search. Summary records pass through too, with the fields that do not apply to them empty. Add your own step after the last node to filter on `record_type`, to store the rows in a sheet or a database, or to send them to a chat.

## Setup

1. Import `n8n-workflow.json` into n8n.
2. Create a credential of type Header Auth. Set the name to `Authorization` and the value to `Bearer <token>`, where `<token>` is your Apify API token. Choose this credential in the node "Run the Actor".
3. Run the workflow once by hand and check the output of the last node.

The workflow file has no credentials in it, so you must add your own.

## What to change

- Search term, country and filters: edit the JSON body of the node "Run the Actor". The body has one search term and the same limits as the example task. The synchronous request waits up to 300 seconds; if a run takes longer, reduce the input (fewer search terms).
- Schedule: edit the node "Every day".
- Fields to keep: edit the node "Keep main fields". Other fields of the record are `record_type`, `source_id`, `page_id`, `page_url`, `status`, `end_at`, `platforms`, `display_format`, `title`, `cta_text`, `image_urls`, `video_urls`, `list_complete`, `ads_shown` and `ads_total`.
- Pricing is listed on the Actor page: https://apify.com/avakode/meta-ad-library-search
