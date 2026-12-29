# WHOOP review dataset

Generated 2026-12-29T20:40:06.346367

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **5**
- Edited since last seen: 1
- Returned again, unchanged: 3490
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 487

## By source

### google_play

- Total reviews: **3069**
- Date range: 2017-08-25T20:34:31 to 2026-12-28T17:41:31
- Rating distribution: 1★: 1149 | 2★: 383 | 3★: 349 | 4★: 289 | 5★: 899
- Average review length: 37.7 words

### app_store

- Total reviews: **914**
- Date range: 2025-11-17T19:06:49 to 2026-12-28T07:37:57
- Rating distribution: 1★: 264 | 2★: 83 | 3★: 90 | 4★: 83 | 5★: 394
- Average review length: 51.9 words

## Combined

- Total reviews: **3983**
- Date range: 2017-08-25T20:34:31 to 2026-12-28T17:41:31
- Rating distribution: 1★: 1413 | 2★: 466 | 3★: 439 | 4★: 372 | 5★: 1293
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 525
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
