# Brand ads from three ad libraries every day

## Name

Brand ads from three ad libraries every day

## Description

This template starts once a day, runs the Brand Ads All Libraries Actor for one brand and keeps the main fields of every ad: library, advertiser, text, start date and link. The Actor reads the Meta, Microsoft and Pinterest ad libraries without any login and writes the ads in one record format. The template asks for one brand, Pinterest in one country and at most 30 results, because the node waits at most 300 seconds for the call; if a run takes longer, reduce the input to fewer targets. Add your own step after the last node to store the rows in a sheet or a database, or to send them to a chat.

## Setup

1. Import `n8n-workflow.json` into n8n.
2. Create a credential of type Header Auth. Set the name to `Authorization` and the value to `Bearer <token>`, where `<token>` is your Apify API token. Choose this credential in the node "Run the Actor".
3. Run the workflow once by hand and check the output of the last node.

The workflow file has no credentials in it, so you must add your own.

## What to change

- Brand, libraries, country and limits: edit the JSON body of the node "Run the Actor". The synchronous request waits up to 300 seconds; if a run is longer, reduce the input (fewer targets). Meta gives about 30 ads per brand, Microsoft gives no dates and no countries, and Pinterest needs a country and matches exact advertiser names.
- Schedule: edit the node "Every day". The libraries do not list ads from new to old, so every run reads the lists again.
- Fields to keep: edit the node "Keep main fields". Other fields of the record are `brand`, `media`, `last_seen`, `regions`, `source_id` and `list_complete`.
- Pricing is listed on the Actor page: https://apify.com/avakode/brand-ads-all-libraries
