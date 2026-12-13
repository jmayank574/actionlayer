# WHOOP review dataset

Generated 2026-12-13T05:06:18.792779

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **2**
- Edited since last seen: 0
- Returned again, unchanged: 3031
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 880

## By source

### google_play

- Total reviews: **3044**
- Date range: 2017-08-25T20:34:31 to 2026-12-11T12:54:03
- Rating distribution: 1★: 1139 | 2★: 379 | 3★: 346 | 4★: 286 | 5★: 894
- Average review length: 37.7 words

### app_store

- Total reviews: **869**
- Date range: 2025-11-17T19:06:49 to 2026-12-09T03:23:27
- Rating distribution: 1★: 253 | 2★: 78 | 3★: 84 | 4★: 83 | 5★: 371
- Average review length: 52.5 words

## Combined

- Total reviews: **3913**
- Date range: 2017-08-25T20:34:31 to 2026-12-11T12:54:03
- Rating distribution: 1★: 1392 | 2★: 457 | 3★: 430 | 4★: 369 | 5★: 1265
- Average review length: 41.0 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 460
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: page 1 returned 0 entries (HTTP 200) -- likely a transient per-storefront throttle from Apple, not a real empty feed. No reviews collected this pull; prior data was left untouched by the upsert.
