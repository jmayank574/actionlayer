# WHOOP review dataset

Generated 2026-12-22T19:50:54.699448

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **3**
- Edited since last seen: 0
- Returned again, unchanged: 3483
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 467

## By source

### google_play

- Total reviews: **3060**
- Date range: 2017-08-25T20:34:31 to 2026-12-20T21:24:47
- Rating distribution: 1★: 1144 | 2★: 383 | 3★: 348 | 4★: 288 | 5★: 897
- Average review length: 37.6 words

### app_store

- Total reviews: **893**
- Date range: 2025-11-17T19:06:49 to 2026-12-21T00:32:17
- Rating distribution: 1★: 259 | 2★: 80 | 3★: 88 | 4★: 83 | 5★: 383
- Average review length: 52.2 words

## Combined

- Total reviews: **3953**
- Date range: 2017-08-25T20:34:31 to 2026-12-21T00:32:17
- Rating distribution: 1★: 1403 | 2★: 463 | 3★: 436 | 4★: 371 | 5★: 1280
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 526
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
