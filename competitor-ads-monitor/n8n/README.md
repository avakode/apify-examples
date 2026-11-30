# Competitor ad changes every day

## Name

Competitor ad changes every day

## Description

This template starts once a day, runs the Competitor Ads Monitor Actor for one Facebook page on the Meta Ad Library and one Pinterest advertiser, and keeps the main fields of every record: the kind of change, the library, the advertiser, the title and the link. The Actor remembers the ads it has seen under the monitor name `n8n`, so the initial run writes the current ads as added, and later runs return the changes and one summary record. Add your own step after the last node to store the rows in a sheet or a database, or to send them to a chat.

## Setup

1. Import `n8n-workflow.json` into n8n.
2. Create a credential of type Header Auth. Set the name to `Authorization` and the value to `Bearer <token>`, where `<token>` is your Apify API token. Choose this credential in the node "Run the Actor".
3. Run the workflow once by hand and check the output of the last node.

The workflow file has no credentials in it, so you must add your own. The synchronous request waits for up to 300 seconds; if a run takes longer, reduce the input (fewer advertisers).

## What to change

- Advertisers: edit the JSON body of the node "Run the Actor". It follows one Facebook page and one Pinterest advertiser. You can add Microsoft advertiser ids in `microsoftAdvertiserIds`. Pinterest needs exact advertiser names.
- Monitor name: keep `monitorName` the same in every run of this workflow, so each run compares with the one before. Give another workflow its own name.
- Schedule: edit the node "Every day".
- Fields to keep: edit the node "Keep main fields". Other fields of the record are `source_id`, `description`, `destination_url`, `image_url`, `video_url`, `format`, `country`, `reach`, `started_at`, `ended_at`, `detected_at` and `target`.
- Pricing is listed on the Actor page: https://apify.com/avakode/competitor-ads-monitor
