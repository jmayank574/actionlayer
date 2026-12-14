# WHOOP review dataset

Generated 2026-12-14T04:12:48.359265

Every row below came from a live Google Play or Apple App Store response — nothing in this dataset is model-generated, inferred, or backfilled. Counts reflect exactly what each source returned.

## Since last pull

- New reviews: **9**
- Edited since last seen: 0
- Returned again, unchanged: 3469
- Carried over from a prior pull (not returned this time, e.g. aged out of Apple's ~500-review RSS window): 444

## By source

### google_play

- Total reviews: **3047**
- Date range: 2017-08-25T20:34:31 to 2026-12-12T14:51:54
- Rating distribution: 1★: 1139 | 2★: 380 | 3★: 347 | 4★: 287 | 5★: 894
- Average review length: 37.6 words

### app_store

- Total reviews: **875**
- Date range: 2025-11-17T19:06:49 to 2026-12-12T08:08:23
- Rating distribution: 1★: 255 | 2★: 78 | 3★: 85 | 4★: 83 | 5★: 374
- Average review length: 52.3 words

## Combined

- Total reviews: **3922**
- Date range: 2017-08-25T20:34:31 to 2026-12-12T14:51:54
- Rating distribution: 1★: 1394 | 2★: 458 | 3★: 432 | 4★: 370 | 5★: 1268
- Average review length: 40.9 words

## Filtering applied

- Dropped as empty/near-empty (<5 words): 518
- Dropped as duplicates (same review_id + text): 0
- No filtering by rating, sentiment, or topic — this is the full unfiltered distribution, 5-star reviews included.

## Rate-limiting / access issues hit during this pull

- App Store: hit Apple's 10-page RSS cap (~500 reviews) — this is a limit of Apple's public feed, not a failure of the pull. Apple does not expose full review history through any public endpoint.
