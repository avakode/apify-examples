# Meta Ad Library Advertiser: code example

This example starts the Meta Ad Library Advertiser Actor from code, waits for the run to end, reads the records of the dataset, prints how many there are and shows three of them. It then saves all records to `results.json` in the folder of the script.

The job is set in `input.json`. It reads the ads that one Facebook page runs now, as the public Meta Ad Library shows them, with the country set to `ALL`, any ad type and any media type, and at most 100 records. Change the page, the country, the status or the other fields to fit your own job, for example `pages`, `onlyChanges`, `country` and `maxResults`.

Note that the Actor reads the list the Ad Library page shows when it is opened, about 30 ads per page. For a large advertiser this is the top of the list, not every ad. The count includes the summary record of each page.

## Run the Python version

1. Put your Apify API token in the environment variable `APIFY_TOKEN`. The file `.env.example` shows the name.
2. Go to the folder `python`.
3. Install the client with `pip install -r requirements.txt`.
4. Run `python3 main.py`.

## Run the Node.js version

1. Put your Apify API token in the environment variable `APIFY_TOKEN`.
2. Go to the folder `node`.
3. Install the client with `npm install`.
4. Run `node main.mjs`.

## What you see

Both scripts print the number of records, then the record type, the page name, the start date and the link of three. A missing value is shown as `None` in Python and `null` in Node.js. The file `results.json` holds every record with all its fields.

The Actor page lists the limits and the pricing: https://apify.com/avakode/meta-ad-library-advertiser
