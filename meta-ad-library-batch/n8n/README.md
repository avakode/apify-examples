# Meta ads of a brand every day

## Name

Meta ads of a brand every day

## Description

This template starts once a day, runs the Meta Ad Library Scraper Actor for one brand and keeps the main fields of every record: record type, the input line, advertiser, ad text and address. The Actor reads the public Meta Ad Library as an anonymous visitor and returns about 30 ads per input, the top of the list that the page shows. Each input also gives one summary record, and it counts in the results. The template asks for at most 10 ads per input and 20 records, because the node waits at most 300 seconds for the call. Add your own step after the last node to store the rows in a sheet or a database, or to send them to a chat.

## Setup

1. Import `n8n-workflow.json` into n8n.
2. Create a credential of type Header Auth. Set the name to `Authorization` and the value to `Bearer <token>`, where `<token>` is your Apify API token. Choose this credential in the node "Run the Actor".
3. Run the workflow once by hand and check the output of the last node.

The workflow file has no credentials in it, so you must add your own.

## What to change

- Brands, domains and pages: edit the list `inputs` in the JSON body of the node "Run the Actor". A synchronous request waits up to 300 seconds. If a run takes longer, reduce the input, with fewer lines in the list.
- Filters: `country`, `activeStatus`, `adType`, `mediaType`, `startDate` and `endDate` are in the same body. Dates are `YYYY-MM-DD` and optional; the template keeps the empty strings from the example task.
- Schedule: edit the node "Every day". Each run reads the pages again, so the output is a snapshot, and you compare two runs yourself.
- Fields to keep: edit the node "Keep main fields". Other fields of the record are `source_id`, `page_id`, `page_url`, `status`, `start_at`, `platforms`, `display_format`, `title`, `link_url`, `cta_text`, `image_urls`, `video_urls`, `list_complete`, `ads_shown`, `ads_total` and `input_type`.
- Pricing is listed on the Actor page: https://apify.com/avakode/meta-ad-library-batch
