# Apify Actor examples by Avakode

Code examples, n8n workflow templates and step-by-step guides for the Actors that Avakode publishes in the Apify Store. Each folder belongs to one Actor and shows the same small run three ways: from Python, from Node.js and from n8n.

## Examples

| Folder | Actor | What the example does |
|---|---|---|
| [aliexpress-search](aliexpress-search/) | [AliExpress Search Scraper](https://apify.com/avakode/aliexpress-search) | Reads the search results for two search words and saves title, price and orders sold of each product. |
| [brand-ads-all-libraries](brand-ads-all-libraries/) | [Brand Ads All Libraries](https://apify.com/avakode/brand-ads-all-libraries) | Collects the ads of two brands from the Meta, Microsoft and Pinterest ad libraries into one table. |
| [competitor-ads-monitor](competitor-ads-monitor/) | [Competitor Ads Monitor](https://apify.com/avakode/competitor-ads-monitor) | Watches one advertiser on the Meta Ad Library and one on Pinterest and reports the changes in their ads since the last run. |
| [dice-jobs](dice-jobs/) | [Dice Jobs Scraper](https://apify.com/avakode/dice-jobs) | Collects remote jobs for one search word, posted in the last seven days. |
| [meta-ad-library-advertiser](meta-ad-library-advertiser/) | [Meta Ad Library Advertiser](https://apify.com/avakode/meta-ad-library-advertiser) | Reads the ads that one Facebook page runs now in the Meta Ad Library. |
| [meta-ad-library-batch](meta-ad-library-batch/) | [Meta Ad Library Batch](https://apify.com/avakode/meta-ad-library-batch) | Collects the ads of a brand, a website domain and a Facebook page from the Meta Ad Library into one table. |
| [meta-ad-library-search](meta-ad-library-search/) | [Meta Ad Library Search](https://apify.com/avakode/meta-ad-library-search) | Finds the ads that run for one search term in the Meta Ad Library. |
| [telegram-channel-posts](telegram-channel-posts/) | [Telegram Channel Posts Scraper](https://apify.com/avakode/telegram-channel-posts) | Exports the latest posts of a public channel. |
| [telegram-channel-search](telegram-channel-search/) | [Telegram Channel Search Scraper](https://apify.com/avakode/telegram-channel-search) | Finds the posts with a keyword in two public channels. |
| [threads-posts](threads-posts/) | [Threads Posts Scraper](https://apify.com/avakode/threads-posts) | Reads the latest public posts of one Threads account with text, date and counts. |
| [wellfound-jobs](wellfound-jobs/) | [Wellfound Jobs Scraper](https://apify.com/avakode/wellfound-jobs) | Collects startup jobs for one role, in one city and remote, with salary and equity. |
| [xing-jobs](xing-jobs/) | [Xing Jobs Scraper](https://apify.com/avakode/xing-jobs) | Collects job postings for one keyword and one city. |

## Guides

Each guide walks through one task: the fields of a record, a run in Apify Console, the same run from Python, repeated runs and the limits of the Actor.

- [How to compare AliExpress prices and orders sold by search word](aliexpress-search/guide.md)
- [How to collect brand ads from Meta, Microsoft and Pinterest](brand-ads-all-libraries/guide.md)
- [How to get alerts when competitors change their ads](competitor-ads-monitor/guide.md)
- [How to find remote Python jobs on Dice posted this week](dice-jobs/guide.md)
- [How to read the ads a Facebook page runs in the Meta Ad Library](meta-ad-library-advertiser/guide.md)
- [How to collect Meta ads of many brands in one table](meta-ad-library-batch/guide.md)
- [How to find ads for a keyword in the Meta Ad Library](meta-ad-library-search/guide.md)
- [How to export the latest posts of a public Telegram channel](telegram-channel-posts/guide.md)
- [How to find Telegram posts by keyword in public channels](telegram-channel-search/guide.md)
- [How to track the latest public posts of a Threads account](threads-posts/guide.md)
- [How to collect startup jobs with salary and equity from Wellfound](wellfound-jobs/guide.md)
- [How to collect public Xing job postings by keyword and city](xing-jobs/guide.md)

## What is in a folder

- `README.md`: what the example does and how to run it.
- `guide.md`: the step-by-step guide to the task.
- `input.json`: the input of the run. The Actor page describes the fields.
- `python/` and `node/`: the same run from Python and from Node.js. The script starts the Actor, waits for the run to end, prints a short summary and saves the records to `results.json`.
- `n8n/`: a workflow template for n8n (`n8n-workflow.json`) and a `README.md` with the setup steps.

## What you need

- An Apify account and its API token. The scripts read the token from the environment variable `APIFY_TOKEN`. Do not write the token in the code and do not commit it.
- Python 3 with `pip`, or Node.js with `npm`.
- n8n, if you want to use the workflow templates.

The runs are started in your own Apify account. Each Actor page lists the limits of the Actor and its pricing.

## Questions and problems

Open an issue on the page of the Actor in the Apify Store and add the input you used.

## License

The examples are published under the MIT License, see [LICENSE](LICENSE).
