# WHOOP review dataset

Generated 2026-12-06T21:08:41.904047

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **8**
- Edited since last seen: 0
- Returned again, unchanged: 3468
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 420

## By source

### google_play

- Total reviews: **3039**
- Date range: 2017-08-25T20:34:31 to 2026-12-05T12:37:13
- Rating distribution: 1★: 1137 | 2★: 378 | 3★: 345 | 4★: 286 | 5★: 893
- Average review length: 37.7 words

### app_store

- Total reviews: **857**
- Date range: 2025-11-17T19:06:49 to 2026-12-04T17:19:04
- Rating distribution: 1★: 252 | 2★: 75 | 3★: 81 | 4★: 83 | 5★: 366
- Average review length: 52.6 words

## Combined

- Total reviews: **3896**
- Date range: 2017-08-25T20:34:31 to 2026-12-05T12:37:13
- Rating distribution: 1★: 1389 | 2★: 453 | 3★: 426 | 4★: 369 | 5★: 1259
- Average review length: 41.0 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 512
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
