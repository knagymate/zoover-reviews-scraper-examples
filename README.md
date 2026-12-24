# Zoover Reviews Scraper: Python & JavaScript examples

Download the guest reviews of hotels on Zoover.nl as JSON, CSV or Excel, with the score, the category ratings and the full Dutch text of every review.

These examples use the [Zoover Reviews Scraper](https://apify.com/knagymate/zoover-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Zoover.

## What you get

- Overall score out of 10 and ratings per category: hygiene, location, room, service, price/quality, often child-friendliness and, in reviews up to October 2025, food and pool
- Review title and full text, the day it was posted and the month of the stay
- Who travelled: `COUPLE`, `FRIENDS`, `SINGLE`, `FAMILY_WITH_YOUNG_CHILDREN`, `FAMILY_WITH_OLDER_CHILDREN`...
- The hotel's reply with its date, when there is one
- Hotel summary next to every review: number of reviews, average score and average per category
- Newest reviews first, with a cutoff date for scheduled runs

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. They hold the scores, the travel party and the month of the stay; names, IDs, exact review dates and all texts are left out. `hasReply` was added for the sample.

## Who it is for

- **Hotels with Dutch guests:** follow new reviews and see which category pulls your score down
- **Tour operators and travel agencies:** compare the hotels you sell on the same categories
- **Travel startups:** add scores and review counts from Zoover to your own hotel data
- **NLP and sentiment research:** Dutch review texts with an overall score and category ratings as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrls": [
        {
            "url": "https://www.zoover.nl/a/128192/side-mare-resort-spa"
        }
    ],
    "maxReviewsPerHotel": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/zoover-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("reviewDate"), item.get("traveledWith"), item.get("reviewScore"), item.get("scoreDetails"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrls: [
    {
      url: "https://www.zoover.nl/a/128192/side-mare-resort-spa"
    }
  ],
  maxReviewsPerHotel: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/zoover-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.reviewDate, item.traveledWith, item.reviewScore, item.scoreDetails);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $2.50 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.13 | $0.05 |
| 1,000 reviews | $2.50 | $1.00 |
| 10,000 reviews | $25.00 | $10.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/zoover-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Read the newest reviews of a hotel | The 50 newest reviews of one hotel in Hurghada, with text, score, category ratings and travel party. | [latest-reviews.json](examples/latest-reviews.json) | [Run it](https://apify.com/knagymate/zoover-reviews-scraper) |
| Monitor new reviews | Only reviews posted on or after the cutoff date. Move the date forward on every scheduled run. Without new reviews you get one summary row. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/zoover-reviews-scraper) |
| Find the weak spots of a hotel | 50 reviews of a hotel with mixed scores. Sort the results by `reviewScore` and compare the values in `scoreDetails` to see where the points are lost. | [find-weak-spots.json](examples/find-weak-spots.json) | [Run it](https://apify.com/knagymate/zoover-reviews-scraper) |
| See how a hotel answers its guests | A hotel that answers its reviews. `reply` holds the text and the date, so you can measure how fast it responds. | [hotel-replies.json](examples/hotel-replies.json) | [Run it](https://apify.com/knagymate/zoover-reviews-scraper) |
| Compare two hotels | Two hotels in Side, Turkey, in one run, 25 newest reviews each. Group the results by `hotelSummary.url`. | [compare-hotels.json](examples/compare-hotels.json) | [Run it](https://apify.com/knagymate/zoover-reviews-scraper) |
| Get only the scores of many hotels | One row per hotel with its review count, average score and category averages. The cutoff date is far in the future, so no review passes and only the summary is returned. | [scores-only.json](examples/scores-only.json) | [Run it](https://apify.com/knagymate/zoover-reviews-scraper) |

## FAQ

**Which links work?** Hotel pages on Zoover.nl, for example `https://www.zoover.nl/a/128192/side-mare-resort-spa`. If there is no hotel behind a link, you get a `summary` row with an `error` message instead of reviews, unless you set `alwaysReturnSummary` to `false`.

**What are the limits?** `maxReviewsPerHotel` is the number of reviews per hotel; it is 100 by default. Several hotels can go into one run.

**Can I sort or filter the reviews?** Reviews come newest first and `cutoffDate` stops at a date. There is no input for score, language or travel party, so filter the results by `reviewScore` or `traveledWith` afterwards.

**What is not returned?** There is no field for the hotel name: `hotelSummary.url` tells you which hotel a row belongs to. Texts are not translated; nearly all of them are in Dutch. `scoreDetails` holds only the categories that Zoover shows for that review.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Zoover and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [TUI Reviews Scraper](https://apify.com/knagymate/tui-reviews-scraper): hotel reviews from TUI, with category ratings, traveler type and recommendation rate.
- [HRS Reviews Scraper](https://apify.com/knagymate/hrs-reviews-scraper): hotel reviews from HRS, with separate positive and negative comments and category ratings.
- [Kurzurlaub Reviews Scraper](https://apify.com/knagymate/kurzurlaub-reviews-scraper): German hotel reviews from Kurzurlaub.de, with category scores and hotelier replies.
- [Loveholidays Reviews Scraper](https://apify.com/knagymate/loveholidays-reviews-scraper): hotel reviews from all 10 loveholidays markets, including the UK, Ireland and Germany.
- [Landal GreenParks Reviews Scraper](https://apify.com/knagymate/landal-reviews-scraper): holiday park reviews from Landal GreenParks, with star ratings and sub-ratings.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
