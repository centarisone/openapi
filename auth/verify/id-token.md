# ID token checks

What an SDK must accept or refuse as the ID token of a sign-in. Every language passes
`testcases/id-token.json`. It sits on top of [jwt-verify.md](../core/jwt-verify.md) and the key
cache.

An ID token is accepted, and its claims returned, only when all of these hold. The first that does
not is the reason:

1. `signature`: RS256, with a key of the issuer. All outcomes of `jwt-verify.md` other than `ok`
   are this one reason.
2. `wrong_typ`: the header's `typ` is absent or `JWT`. An access token (`at+jwt`) and a logout token
   (`logout+jwt`) are refused.
3. `wrong_issuer`: `iss` is the configured issuer.
4. `wrong_audience`: `aud` is the string `client_id`. A list is refused, also one that holds it.
5. `expired`: `exp` is a number later than now. No leeway. A token without `exp` is refused.
6. `not_yet_valid`: `nbf`, when it is there, is a number not later than now.
7. `wrong_nonce`: `nonce` is the attempt's nonce, compared in constant time. A token without one is
   refused.
8. `no_subject`: `sub` is a string that is not empty.

Other claims never refuse the token. `email`, `email_verified`, `name`, `org_id`, `sid`, `auth_time`,
`iat` and `organizations` (a list of `organization_number`, `slug` and `name`) are given to the caller
when they have the right type, and are absent when they do not.

`aud` differs by token: an ID token is for the application (`client_id`), an access token for the
project. Never check one by the rule of the other.

## Cases

The file gives `configured_issuer`, `client_id`, `nonce`, `now` and `jwks` for all cases. Each case
gives a `token` and `outcome: "ok"` with the `claims` that the caller gets, or `outcome: "rejected"` with the `reason`.
