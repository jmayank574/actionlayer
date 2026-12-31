# WHOOP review dataset

Generated 2026-12-31T20:26:55.825266

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **2**
- Edited since last seen: 0
- Returned again, unchanged: 3499
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 492

## By source

### google_play

- Total reviews: **3071**
- Date range: 2017-08-25T20:34:31 to 2026-12-29T06:26:46
- Rating distribution: 1★: 1149 | 2★: 385 | 3★: 349 | 4★: 289 | 5★: 899
- Average review length: 37.7 words

### app_store

- Total reviews: **922**
- Date range: 2025-11-17T19:06:49 to 2026-12-29T10:53:13
- Rating distribution: 1★: 268 | 2★: 85 | 3★: 92 | 4★: 83 | 5★: 394
- Average review length: 51.9 words

## Combined

- Total reviews: **3993**
- Date range: 2017-08-25T20:34:31 to 2026-12-29T10:53:13
- Rating distribution: 1★: 1417 | 2★: 470 | 3★: 441 | 4★: 372 | 5★: 1293
- Average review length: 41.0 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 522
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
