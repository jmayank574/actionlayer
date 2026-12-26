# WHOOP review dataset

Generated 2026-12-26T17:57:11.892558

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **5**
- Edited since last seen: 0
- Returned again, unchanged: 3487
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 478

## By source

### google_play

- Total reviews: **3066**
- Date range: 2017-08-25T20:34:31 to 2026-12-25T16:02:55
- Rating distribution: 1★: 1146 | 2★: 383 | 3★: 349 | 4★: 289 | 5★: 899
- Average review length: 37.6 words

### app_store

- Total reviews: **904**
- Date range: 2025-11-17T19:06:49 to 2026-12-24T15:19:21
- Rating distribution: 1★: 260 | 2★: 82 | 3★: 89 | 4★: 83 | 5★: 390
- Average review length: 52.1 words

## Combined

- Total reviews: **3970**
- Date range: 2017-08-25T20:34:31 to 2026-12-25T16:02:55
- Rating distribution: 1★: 1406 | 2★: 465 | 3★: 438 | 4★: 372 | 5★: 1289
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 526
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
