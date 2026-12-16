# WHOOP review dataset

Generated 2026-12-16T21:34:25.827796

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **2**
- Edited since last seen: 0
- Returned again, unchanged: 3477
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 453

## By source

### google_play

- Total reviews: **3052**
- Date range: 2017-08-25T20:34:31 to 2026-12-14T13:35:44
- Rating distribution: 1★: 1140 | 2★: 381 | 3★: 347 | 4★: 287 | 5★: 897
- Average review length: 37.7 words

### app_store

- Total reviews: **880**
- Date range: 2025-11-17T19:06:49 to 2026-12-14T09:33:15
- Rating distribution: 1★: 257 | 2★: 78 | 3★: 87 | 4★: 84 | 5★: 374
- Average review length: 52.5 words

## Combined

- Total reviews: **3932**
- Date range: 2017-08-25T20:34:31 to 2026-12-14T13:35:44
- Rating distribution: 1★: 1397 | 2★: 459 | 3★: 434 | 4★: 371 | 5★: 1271
- Average review length: 41.0 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 521
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
