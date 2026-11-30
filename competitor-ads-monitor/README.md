# Competitor Ads Monitor: code example

This example starts the Competitor Ads Monitor Actor from code, waits for the run to end, reads the records of the dataset, prints how many there are and shows three of them. It then saves all records to `results.json` in the folder of the script.

The job is set in `input.json`. It watches one Facebook page on the Meta Ad Library and one Pinterest advertiser for France. The list of Microsoft advertiser ids is empty, and you can add Microsoft advertisers there. The monitor name is `example`, and the box to report current ads at the start is on.

The monitor remembers the ads it has seen under the monitor name, in your Apify account. With the box on, the initial run writes the current ads as `added`. Run the same example a second time with the same monitor name: it returns just the changes since the initial run and one summary record.

## Run the Python version

1. Put your Apify API token in the environment variable `APIFY_TOKEN`. The file `.env.example` shows the name. Do not write the token in the code.
2. Go to the folder `python`.
3. Install the client with `pip install -r requirements.txt`.
4. Run `python3 main.py`.

## Run the Node.js version

1. Put your Apify API token in the environment variable `APIFY_TOKEN`.
2. Go to the folder `node`.
3. Install the client with `npm install`.
4. Run `node main.mjs`.

## What you see

Both scripts print the number of records, then the change, the advertiser and the link of three records. The summary record has no advertiser and no link, so they show as `None` in Python and `null` in Node.js. The file `results.json` holds every record.

The Actor page lists the limits and the pricing: https://apify.com/avakode/competitor-ads-monitor
