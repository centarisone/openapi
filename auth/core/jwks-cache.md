# JWKS cache

The cache a client keeps in front of `jwks_uri`. Every language passes
`testcases/jwks-cache.json`.

Rules:

- A fresh fetch is cached for a bounded TTL. Within the TTL, a lookup for a `kid` present in the
  cached set never re-fetches.
- A lookup for a `kid` **not** in the cached set triggers exactly one re-fetch (key rotation:
  centarisone publishes the new key before it signs with it, but a client may still be holding
  the old set). If the `kid` is in the freshly fetched set, the lookup succeeds.
- If the `kid` is still missing after that one re-fetch, the lookup fails as an unknown key: the
  cache does not retry in a loop, and it does not trust a key it was never told about. A kid
  confirmed missing this way is itself cached: a repeated lookup of the *same* unknown `kid`
  within the TTL window is a cache hit (a confirmed miss), not another re-fetch.
- Anyone can send a token with a made-up `kid`, so these re-fetches have a limit: after one that was
  triggered by an unknown `kid`, the next such re-fetch starts at least 10 seconds after that one
  ended, for all `kid`s together. A lookup in between that needs one fails at once as an unknown key, and its `kid` is not
  remembered as missing. While a fetch is running, a lookup that needs one waits for that fetch and
  takes its answer, and never starts another after it: right after a rotation, many good tokens carry
  a `kid` that only this fetch brings. The first fetch and a fetch after the TTL do not count.
- While the set is fresh, nobody waits for a fetch that has been running for 2 seconds. The limit
  counts from the start of the fetch, not of the lookup: a lookup that comes later fails at once.
  It fails as "CentarisOne cannot be reached", not as an unknown key. Otherwise a key endpoint that
  hangs lets made-up `kid`s hold every worker of an API. The caller that started the fetch has the
  same limit where the fetch can go on without it.
- Neither that limit nor the 10 seconds hold for the check of tokens that just came from the token
  endpoint: the code or refresh token is used up by then, and nobody else can put a made-up `kid`
  there. This check waits for the whole fetch, and when the `kid` is still unknown it makes one fetch
  of its own.
- A `kid` over 256 bytes is an unknown key without a fetch. The list of `kid`s known to be missing has
  a limit too (about 1000).
- An answer without one usable RSA key is a failed fetch: the set before it stays. After a failed
  fetch, a lookup in the next second that needs a fetch gets the same failure without one. A failed
  fetch is not "unknown key": the caller sees that CentarisOne cannot be reached. This holds for the
  10 seconds too: when the last fetch failed, a lookup in between that needs one fails that way, since
  nobody knows whether its `kid` is new.
- One fetch runs at a time. A lookup that the cache can answer never waits for it.
- Once the TTL has elapsed, the next lookup re-fetches even if the `kid` it wants was already in
  the stale set (rotation may have removed it).

## Cases

Each case in `testcases/jwks-cache.json` gives:

- `ttl_secs`: the cache's configured TTL.
- `fetches`: the ordered list of key-id sets the fetcher would return, one per call the cache is
  allowed to make.
- `steps`: in order, `{ "at_secs", "lookup_kid" }`, a lookup at a simulated time offset.

For each step, `expect_fetch_count` is the total number of fetches the cache should have made by
then (inclusive), and `expect_found` says whether `lookup_kid` was resolved.
