# WHOOP review dataset

Generated 2026-12-21T21:32:07.860820

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **7**
- Edited since last seen: 1
- Returned again, unchanged: 3478
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 464

## By source

### google_play

- Total reviews: **3060**
- Date range: 2017-08-25T20:34:31 to 2026-12-20T21:24:47
- Rating distribution: 1★: 1144 | 2★: 383 | 3★: 348 | 4★: 288 | 5★: 897
- Average review length: 37.6 words

### app_store

- Total reviews: **890**
- Date range: 2025-11-17T19:06:49 to 2026-12-20T02:09:15
- Rating distribution: 1★: 259 | 2★: 79 | 3★: 87 | 4★: 82 | 5★: 383
- Average review length: 52.3 words

## Combined

- Total reviews: **3950**
- Date range: 2017-08-25T20:34:31 to 2026-12-20T21:24:47
- Rating distribution: 1★: 1403 | 2★: 462 | 3★: 435 | 4★: 370 | 5★: 1280
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 525
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
