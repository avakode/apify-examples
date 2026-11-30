# Brand Ads All Libraries: code example

This example starts the Brand Ads All Libraries Actor from code, waits for the run to end, reads the records of the dataset, prints how many there are and shows three of them. It then saves all records to `results.json` in the folder of the script.

The job is set in `input.json`. It reads the ads of two brands from the Meta, Microsoft and Pinterest ad libraries, with Pinterest in France and Germany, up to 30 ads per brand and library and at most 100 results in total. Change the brands, the libraries, the countries or the limits to fit your own job. The fields of the input are `brands`, `libraries`, `countries`, `maxAdsPerBrand` and `maxResults`.

Note that the libraries differ. Meta gives about 30 ads per brand. Microsoft gives no dates and no countries, so those fields are `null`. Pinterest matches exact advertiser names, so a website domain gives nothing there.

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

Both scripts print the number of records, then the library, the advertiser and the link of three ads. A missing value is shown as `None` in Python and `null` in Node.js. The file `results.json` holds every record with all its fields.

The Actor page lists the limits and the pricing: https://apify.com/avakode/brand-ads-all-libraries
