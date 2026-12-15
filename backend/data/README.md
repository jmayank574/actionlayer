# WHOOP review dataset

Generated 2026-12-15T10:38:50.493993

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **4**
- Edited since last seen: 0
- Returned again, unchanged: 3036
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 886

## By source

### google_play

- Total reviews: **3051**
- Date range: 2017-08-25T20:34:31 to 2026-12-14T06:22:09
- Rating distribution: 1★: 1140 | 2★: 381 | 3★: 347 | 4★: 287 | 5★: 896
- Average review length: 37.7 words

### app_store

- Total reviews: **875**
- Date range: 2025-11-17T19:06:49 to 2026-12-12T08:08:23
- Rating distribution: 1★: 255 | 2★: 78 | 3★: 85 | 4★: 83 | 5★: 374
- Average review length: 52.3 words

## Combined

- Total reviews: **3926**
- Date range: 2017-08-25T20:34:31 to 2026-12-14T06:22:09
- Rating distribution: 1★: 1395 | 2★: 459 | 3★: 432 | 4★: 370 | 5★: 1270
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 460
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: page 1 returned 0 entries (HTTP 200) -- likely a transient per-storefront throttle from Apple, not a real empty feed. No reviews collected this pull; prior data was left untouched by the upsert.
