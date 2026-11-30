# Facebook Ad Library Scraper: code example

This example starts the Facebook Ad Library Scraper Actor from code, waits for the run to end, reads the records of the dataset, prints how many there are and shows three of them. It then saves all records to `results.json` in the folder of the script.

The job is set in `input.json`. It searches the public Meta Ad Library for the search term in the file, among ads running now in the US, with any ad type and media type, and at most 100 records. Change the term, the country or the other fields to fit your own job.

Note that the Actor reads about 30 ads per search: the list the Ad Library page shows when it is opened. For broad searches this is the top of the list, not every ad. Each search also writes one summary record.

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

Both scripts print the number of records, then the record type, the advertiser page name and the link of three records. A missing value is shown as `None` in Python and `null` in Node.js. The file `results.json` holds every record; to keep ads alone, filter on `record_type` equal to `ad`.

The Actor page lists the limits and the pricing: https://apify.com/avakode/meta-ad-library-search
