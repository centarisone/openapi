# Authorization Code + PKCE flow

The state machine around the two crypto primitives in `pkce-challenge.md` and
`redirect-uri.md`: `begin_login` mints an attempt, `exchange_code` redeems it. Every language
passes `testcases/pkce-flow.json` for the parts below that don't need a live token endpoint.

## `begin_login`

- Generates `state`, `nonce` and `code_verifier` with a CSPRNG. None of the three is ever reused
  across a later attempt.
- `code_verifier` is 43–128 characters (`pkce-challenge.md`); `code_challenge_method` is always
  `S256`.
- The redirect URI it builds the authorize URL with is a loopback URI using the literal IP
  (`127.0.0.1` or `::1`), never the hostname `localhost`, and never anything else
  (`redirect-uri.md`). `begin_login` must reject a `redirect_uri` outright (before building any
  URL) unless it is `http` to the literal loopback IP. This is not the same check as
  `redirect-uri.md`'s `registered`-vs-`requested` comparison (that one compares two URIs this
  package doesn't control the first of); this one is a one-argument allowlist on the single
  `redirect_uri` a caller hands to `begin_login`. `testcases/begin-login-redirect-uri.json`
  covers it: each case gives a `redirect_uri` and whether `begin_login` should accept it
  (`allowed: true`) or reject it (`allowed: false`). A non-loopback host (including a fully
  remote one), `https` on loopback, and `localhost` must all be rejected.

## `exchange_code`

Given the attempt from `begin_login`, an authorization `code`, and the `state` the redirect
actually carried back:

1. **`state` is checked first, before any network call.** A mismatch is a hard failure
   (`PkceError::StateMismatch`) and the token endpoint is never contacted: a forged or crossed
   callback must not spend the authorization code.
2. Only once `state` matches does it POST to the token endpoint: `code`, `redirect_uri` (must be
   the same one from the attempt), `code_verifier`, `grant_type=authorization_code`. No client
   secret: this package targets clients that cannot hold one. `client_id` goes in the form.
   One request, with no retry and no redirect: a code works once.
3. The ID token that comes back is checked by [id-token.md](../verify/id-token.md), with the
   attempt's nonce. Which check failed is part of the error.
4. The callback carries `iss` (RFC 9207), which must be the configured issuer. This is checked with
   `state`, before any network call. A callback without it is refused.

The attempt also names the issuer and `client_id` it was made for, and another client refuses it.
Scopes, the empty code, the errors and the callback with an error follow
[web-client.md](web-client.md).

## A listener on the person's machine

An SDK that brings one waits until its deadline for the real callback: `GET` on the path of
`redirect_uri`, with one `state` equal to the attempt's. It answers 404 to anything else and goes on
waiting, so a stray request, a silent connection or another program cannot end the sign-in. The
deadline covers the whole wait, whatever a connection does.

## Cases

`testcases/pkce-flow.json` covers the part with no token endpoint involved: given an attempt's
`state` and a `returned_state`, does `exchange_code` reject before doing anything else? Each
case gives `attempt_state`, `returned_state`, and `expect_state_checked_first: true` (meaning: on
a mismatch, no HTTP call is made) with `expect_outcome: "state_mismatch" | "proceeds"`. The
token-endpoint and nonce-check behavior for the `"proceeds"` case is covered by this package's own
integration tests (fixture ID tokens), not by this JSON file, since it needs a full JWKS + ID
token pair per case.
