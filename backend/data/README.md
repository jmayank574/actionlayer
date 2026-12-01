# WHOOP review dataset

Generated 2026-12-01T03:38:33.114885

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **5**
- Edited since last seen: 1
- Returned again, unchanged: 3461
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 405

## By source

### google_play

- Total reviews: **3031**
- Date range: 2017-08-25T20:34:31 to 2026-11-29T04:31:12
- Rating distribution: 1★: 1136 | 2★: 378 | 3★: 343 | 4★: 285 | 5★: 889
- Average review length: 37.7 words

### app_store

- Total reviews: **841**
- Date range: 2025-11-17T19:06:49 to 2026-11-29T07:17:13
- Rating distribution: 1★: 248 | 2★: 74 | 3★: 77 | 4★: 81 | 5★: 361
- Average review length: 52.3 words

## Combined

- Total reviews: **3872**
- Date range: 2017-08-25T20:34:31 to 2026-11-29T07:17:13
- Rating distribution: 1★: 1384 | 2★: 452 | 3★: 420 | 4★: 366 | 5★: 1250
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 511
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
