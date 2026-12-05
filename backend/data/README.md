# WHOOP review dataset

Generated 2026-12-05T21:11:20.466799

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **2**
- Edited since last seen: 0
- Returned again, unchanged: 3471
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 415

## By source

### google_play

- Total reviews: **3036**
- Date range: 2017-08-25T20:34:31 to 2026-12-04T06:15:32
- Rating distribution: 1★: 1136 | 2★: 378 | 3★: 345 | 4★: 285 | 5★: 892
- Average review length: 37.7 words

### app_store

- Total reviews: **852**
- Date range: 2025-11-17T19:06:49 to 2026-12-02T22:51:17
- Rating distribution: 1★: 250 | 2★: 75 | 3★: 81 | 4★: 83 | 5★: 363
- Average review length: 52.3 words

## Combined

- Total reviews: **3888**
- Date range: 2017-08-25T20:34:31 to 2026-12-04T06:15:32
- Rating distribution: 1★: 1386 | 2★: 453 | 3★: 426 | 4★: 368 | 5★: 1255
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 511
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
