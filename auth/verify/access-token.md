# Access token verification

What `verify_access_token` must accept or reject, given a JWK Set, a configured issuer, and a
configured audience (the consuming product's project id). Every language passes
`testcases/access-token.json`. This sits directly on top of `core/jwt-verify.md`'s
signature check and adds the business rules a centarisone access token must satisfy.

A token is accepted, and its claims (`centarisone`'s `AccessClaims`:
`iss, sub, aud, exp, iat, jti, client_id, scope, sid, email?, name?, org_id?, roles[],
permissions[]`) returned, only when **all** of:

1. The signature verifies against the configured JWKS (unknown `kid` ⇒ reject; one refresh is
   attempted first, per `core/jwks-cache.md`).
2. The JWT header's `typ` is exactly `"at+jwt"` (RFC 9068): an ID token or any other token type
   must not be accepted here, even if otherwise well-formed and validly signed.
3. `iss` equals the issuer this verifier was configured with (not just "is a valid issuer
   string", the exact configured value).
4. `aud` equals the configured audience exactly: the consuming product's centarisone project id
   (`centarisone`'s `docs/integration.md`: "Access token pengguna ... Audience yang diharapkan:
   ID project"). A correctly-signed, unexpired token issued for a *different* project must still
   be rejected: this is what stops cross-project audience confusion, where a token meant for one
   product's API would otherwise verify unchanged against another's.
5. `exp` is a number later than now, without leeway. A token without it counts as expired.
6. `nbf`, when it is there, is a number not later than now.
7. `sub` and `client_id` are text and not empty; `jti`, `scope` and `sid` are text (`sid` is empty for
   a service account); `iat` is a number. `email`, `name`, `org_id`, `roles` and `permissions` may be
   absent, but have the right type when they are there; `null` is a wrong type.

The checks run in this order and the first that fails is the reason. An absent `iss` or `aud`, or an
`aud` that is a list, fails check 3 or 4. The verifier refuses to be made without an audience.

Any other case is a rejection, with a reason a caller can branch on: `signature` (core's
`unknown_kid` / `unsupported_alg` / `bad_signature` / `malformed`, all collapsed, since a caller
does not need the subtype to decide "reject"), `wrong_typ`, `wrong_issuer`, `wrong_audience`,
`expired`, `not_yet_valid`, `malformed_claims`. Keys that cannot be fetched are not a rejection of the
token: an API answers 503 then, not 401.

## What roles and permissions mean

They hold the grants without a condition, for the organization in `org_id`, as they were when the
token was issued. They know nothing of policies: a permission that a deny policy takes away is still
in the list, and a grant with a condition is not there at all. A project that uses conditions or
policies asks the [permission check](authz-check.md) and does not decide from these claims.

## Cases

Each case in `testcases/access-token.json` gives `jwks` (reused per case or shared, see the
file), `configured_issuer`, `configured_audience`, `now` (unix seconds, so `exp` checks are
deterministic), a `token`, and either `outcome: "ok"` with the expected `claims`, or
`outcome: "rejected"` with `reason`.
