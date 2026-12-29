# Sign-in for a web application

A web application has a server that keeps a client secret. It signs people in with the same
authorization code and PKCE as [pkce-flow.md](pkce-flow.md), and the rules there about `state`,
`nonce` and `code_verifier` hold here too. The two are separate clients: this one always needs a
secret, that one never takes one.

## Set-up

- The client takes the issuer, `client_id`, `client_secret`, `redirect_uri` and the project number.
  An empty secret or `client_id` is refused, and so is a project number that is not 16 digits.
- `redirect_uri` is `https`. Plain `http` is accepted for `127.0.0.1`, `[::1]` and `localhost` only.
  A fragment, or a user name before the host, is refused. `testcases/web-redirect-uri.json`.
- The issuer is `https`. Plain `http` is accepted for the same three local hosts only. This holds for
  the desktop client too.
- The document of [discovery.md](../core/discovery.md) names the configured issuer, or nothing else
  in it is used.

## Start

`begin_login` returns an attempt: the address for the browser, `state`, `nonce`, `code_verifier` and
`redirect_uri`. The callback is another request, often on another machine, so the application can
store the attempt and make it again from what it stored. It also names the issuer and `client_id` it
was made for. Its debug output shows no secret.

The attempt must be tied to the browser that started it, for example with its key in a cookie that is
`HttpOnly`, `Secure` and `SameSite=Lax`. Finding it by the `state` of the callback alone is not enough:
then a link from somebody else signs the person in to that somebody's account.

The address is `authorization_endpoint` with `response_type=code`, `client_id`, `redirect_uri`,
`scope`, `state`, `nonce`, `code_challenge` and `code_challenge_method=S256`. Optional:

- `organization_number`: 16 digits, or the call fails before any request. Never `organization_id`.
- `idp_hint`, `login_hint` and `prompt`, sent as given.

`scope` is `openid email profile offline_access` unless the caller gives its own, which must hold
`openid` as a word of its own. The desktop client has the same default and rule. `testcases/authorize-url.json` gives the input and every parameter to expect, no more.

## Callback

`exchange_code(attempt, code, state, iss)`, in this order:

1. The attempt is for this issuer and `client_id`. `state` is the attempt's, compared in constant time.
   `iss` is there and is the configured issuer (one `/` at the end aside). `code` is not empty.
   Otherwise no request goes out.
2. One `POST` to `token_endpoint` with `grant_type=authorization_code`, `code`, `redirect_uri` and
   `code_verifier`.
3. The ID token by [id-token.md](../verify/id-token.md).
4. The access token by [access-token.md](../verify/access-token.md), with the project number as
   audience. Its `client_id` is ours, and its `sub` is that of the ID token.

It returns the claims of both and the access, ID and refresh token. There is a refresh token only
when `offline_access` was given.

A callback with `error` instead of `code` is checked in the same way first: `check_callback(attempt,
state, iss)` is check 1 without the code. Until it passes, the application ignores the callback and
keeps the attempt; otherwise anyone could cancel a sign-in with a link.

The application takes the attempt out of its store in one step, after `check_callback` and before
`exchange_code`. A callback that the browser sends twice then finds no attempt; sending its code a
second time would end the sign-in. When `exchange_code` then fails before its request went out, the
application can call it again with the attempt it still holds, or put the attempt back.

After the sign-in the application gives the browser a new session ID.

## Talking to the endpoints

- The client signs in with HTTP Basic (`client_secret_basic`): `client_id` and secret are each
  form-encoded, joined with `:` and put in base64. `testcases/basic-auth.json`. The secret is never
  in the body or the address.
- A time limit on each request. No redirect is followed. No request with a code or a refresh token
  is sent twice.
- Discovery and the keys are fetched before a code or refresh token is sent, so none is spent when the
  answer could not be checked. If the check of the answer fails all the same, the call fails and
  returns no token, and the person signs in again.
- `unavailable` says whether the request with the code or refresh token went out. Before it, nothing
  is used up and the call can be made again. After it, the code or token may be used up: the person
  signs in again, and nobody sends it a second time.
- Where the language lets a caller cancel, a cancelled call does not stop a request with a code or
  refresh token that is already going out; only the time limit does.
- `testcases/token-response.json` gives the status and body of an answer and the outcome:
  `tokens`, `invalid_grant` (the person signs in again), `invalid_client` (the secret or `client_id`
  is wrong), `unavailable` (429, 5xx, a failed connection), or `unexpected` (anything else, also a 200 without an access
  token or without `token_type` Bearer, or a body over 1 MiB). An error can show the OAuth `error` code, never the body.
- `expires_in` may be absent. One that is not a whole number from 0 up counts as absent.
- Beyond the reasons of [access-token.md](../verify/access-token.md), an access token is refused as
  `wrong_client` or `wrong_subject` in step 4.
- The time limit covers the connection and TLS too. Where DNS is not covered, the SDK says so.

## After sign-in

- `refresh(refresh_token)`: returns a new access and refresh token, and checks the access token as
  in step 4 except the comparison with an ID token. The ID token in this answer is not used. An answer
  without a refresh token, or with the old one, is `unexpected`. The old one is used up: using it again ends the whole
  sign-in. So the application stores the new one before anything else, and lets one refresh run at a
  time for each sign-in.
- `revoke(refresh_token)`: `POST` to `revocation_endpoint` with `token` and
  `token_type_hint=refresh_token`.
- `sign_out_url(id_token?, return_to?, state?)`: `end_session_endpoint` with `client_id` and, when
  given, `id_token_hint`, `post_logout_redirect_uri` and `state`. `testcases/sign-out-url.json`.
- `client_credentials()`: a token for the application's own service account. Checked as in step 4,
  with `sub` equal to `client_id` in place of the comparison. There is no ID or refresh token.

`revoke` and `sign_out_url` fail when discovery does not name their endpoint.

## What the SDK does not do

It stores no token, sets no cookie, and knows no web framework. No error, log line or debug output
holds a secret, code, verifier, nonce, state or token.
