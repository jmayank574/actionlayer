# WHOOP review dataset

Generated 2026-12-25T19:14:45.314266

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **3**
- Edited since last seen: 3
- Returned again, unchanged: 3484
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 475

## By source

### google_play

- Total reviews: **3065**
- Date range: 2017-08-25T20:34:31 to 2026-12-24T11:22:29
- Rating distribution: 1★: 1145 | 2★: 383 | 3★: 349 | 4★: 289 | 5★: 899
- Average review length: 37.6 words

### app_store

- Total reviews: **900**
- Date range: 2025-11-17T19:06:49 to 2026-12-23T19:55:19
- Rating distribution: 1★: 259 | 2★: 81 | 3★: 89 | 4★: 83 | 5★: 388
- Average review length: 52.1 words

## Combined

- Total reviews: **3965**
- Date range: 2017-08-25T20:34:31 to 2026-12-24T11:22:29
- Rating distribution: 1★: 1404 | 2★: 464 | 3★: 438 | 4★: 372 | 5★: 1287
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 527
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
