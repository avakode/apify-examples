# Meta Ad Library Scraper: code example

This example starts the Meta Ad Library Scraper Actor from code, waits for the run to end, reads the records of the dataset, prints how many there are and shows three of them. It then saves all records to `results.json` in the folder of the script.

The job is set in `input.json`. It reads the ads running now in the country `US` for three lines: a brand name, a website domain and a Facebook page link. It asks for up to 30 ads per line and stops at 300 records. Change the list, the country or the other fields to fit your own job.

Note that each line gives about 30 ads, the list the Ad Library page shows when it is opened. For a large advertiser this is the top of the list. The dataset also holds one summary record for each line, and these count in the number of records.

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

Both scripts print the number of records, then the record type, your input line, the advertiser name and the address of three records. A missing value is shown as `None` in Python and `null` in Node.js. The file `results.json` holds every record with all its fields.

The Actor page lists the limits and the pricing: https://apify.com/avakode/meta-ad-library-batch
