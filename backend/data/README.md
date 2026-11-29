# WHOOP review dataset

Generated 2026-11-29T21:11:52.276974

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **4**
- Edited since last seen: 0
- Returned again, unchanged: 3463
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 400

## By source

### google_play

- Total reviews: **3030**
- Date range: 2017-08-25T20:34:31 to 2026-11-28T17:57:40
- Rating distribution: 1★: 1136 | 2★: 378 | 3★: 343 | 4★: 284 | 5★: 889
- Average review length: 37.7 words

### app_store

- Total reviews: **837**
- Date range: 2025-11-17T19:06:49 to 2026-11-27T16:24:41
- Rating distribution: 1★: 245 | 2★: 74 | 3★: 76 | 4★: 82 | 5★: 360
- Average review length: 52.4 words

## Combined

- Total reviews: **3867**
- Date range: 2017-08-25T20:34:31 to 2026-11-28T17:57:40
- Rating distribution: 1★: 1381 | 2★: 452 | 3★: 419 | 4★: 366 | 5★: 1249
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 511
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
