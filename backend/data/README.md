# WHOOP review dataset

Generated 2026-12-02T11:39:01.761146

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **5**
- Edited since last seen: 0
- Returned again, unchanged: 3462
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 410

## By source

### google_play

- Total reviews: **3032**
- Date range: 2017-08-25T20:34:31 to 2026-11-30T19:14:45
- Rating distribution: 1★: 1136 | 2★: 378 | 3★: 343 | 4★: 285 | 5★: 890
- Average review length: 37.7 words

### app_store

- Total reviews: **845**
- Date range: 2025-11-17T19:06:49 to 2026-11-30T06:14:42
- Rating distribution: 1★: 249 | 2★: 75 | 3★: 79 | 4★: 81 | 5★: 361
- Average review length: 52.2 words

## Combined

- Total reviews: **3877**
- Date range: 2017-08-25T20:34:31 to 2026-11-30T19:14:45
- Rating distribution: 1★: 1385 | 2★: 453 | 3★: 422 | 4★: 366 | 5★: 1251
- Average review length: 40.8 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 511
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
