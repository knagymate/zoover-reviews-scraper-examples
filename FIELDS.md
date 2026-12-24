# Output fields of the Zoover Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `recordType` | string | `review`, or `summary` for a row with hotel scores only | `review` |
| `reviewDate` | string | When the review was posted | **personal** |
| `travelDate` | string | Month of the stay, given as its first day | `2026-02-01 00:00:00+00:00` |
| `scoreDetails` | object | Category ratings of this review, for example `hygiene`, `location` or `service` |  |
| `reviewLanguage` | string | Language or locale of the review | `nl` |
| `reviewTitle` | string | Title of the review | **personal** |
| `userName` | string | Display name of the reviewer | **personal** |
| `traveledWith` | string | Travel party, for example `COUPLE` or `FRIENDS` | `COUPLE` |
| `reviewId` | string or integer | ID of the review on Zoover | **personal** |
| `reviewHeliosId` | string or integer | Second ID of the review on Zoover | **personal** |
| `reviewScore` | integer | Overall score of the review (0-10) | `8` |
| `likes` | integer | Number of likes on the review | `0` |
| `reviewText` | string | Full text of the review | **personal** |
| `reply` | object | Reply of the hotel, `null` if there is none |  |
| `reply.entryDate` | string | Date of the reply | **personal** |
| `reply.replyText` | string | Text of the reply | **personal** |
| `reply.replierPosition` | string | Role of the person who replied | `Owner` |
| `userVerified` | boolean | Whether the reviewer is verified | `true` |
| `images` | array | Links of the images attached to the review | **personal** |
| `error` | string | Set on a summary record when no hotel was found at the start URL (dead or removed page). |  |
| `hotelSummary` | object | The hotel and its scores |  |
| `hotelSummary.url` | string | The hotel link you entered | `https://www.zoover.nl/a/450612/royal-star-beach-resort` |
| `hotelSummary.id` | string | ID of the hotel on Zoover | `25474963-452a-4f96-a808-9f2923e9bb08` |
| `hotelSummary.reviewCount` | integer | Number of reviews of the hotel | `88` |
| `hotelSummary.reviewScore` | number | Average score of the hotel (0-10) | `7.1` |
| `hotelSummary.scoreDetails` | object | Average score of the hotel per category |  |
