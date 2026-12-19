# WHOOP review dataset

Generated 2026-12-19T17:29:31.649807

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **2**
- Edited since last seen: 2
- Returned again, unchanged: 3479
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 456

## By source

### google_play

- Total reviews: **3056**
- Date range: 2017-08-25T20:34:31 to 2026-12-18T14:00:47
- Rating distribution: 1★: 1142 | 2★: 383 | 3★: 347 | 4★: 287 | 5★: 897
- Average review length: 37.6 words

### app_store

- Total reviews: **883**
- Date range: 2025-11-17T19:06:49 to 2026-12-17T04:17:20
- Rating distribution: 1★: 257 | 2★: 78 | 3★: 87 | 4★: 83 | 5★: 378
- Average review length: 52.4 words

## Combined

- Total reviews: **3939**
- Date range: 2017-08-25T20:34:31 to 2026-12-18T14:00:47
- Rating distribution: 1★: 1399 | 2★: 461 | 3★: 434 | 4★: 370 | 5★: 1275
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 522
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
