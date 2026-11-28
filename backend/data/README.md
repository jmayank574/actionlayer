# WHOOP review dataset

Generated 2026-11-28T20:47:58.107854

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **6**
- Edited since last seen: 0
- Returned again, unchanged: 3459
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 398

## By source

### google_play

- Total reviews: **3028**
- Date range: 2017-08-25T20:34:31 to 2026-11-27T16:54:22
- Rating distribution: 1★: 1136 | 2★: 377 | 3★: 343 | 4★: 284 | 5★: 888
- Average review length: 37.7 words

### app_store

- Total reviews: **835**
- Date range: 2025-11-17T19:06:49 to 2026-11-27T03:22:51
- Rating distribution: 1★: 244 | 2★: 74 | 3★: 76 | 4★: 81 | 5★: 360
- Average review length: 52.5 words

## Combined

- Total reviews: **3863**
- Date range: 2017-08-25T20:34:31 to 2026-11-27T16:54:22
- Rating distribution: 1★: 1380 | 2★: 451 | 3★: 419 | 4★: 365 | 5★: 1248
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 510
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
