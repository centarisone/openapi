# Discovery

Parsing a centarisone OIDC discovery document (`GET /.well-known/openid-configuration`). Every
language passes `testcases/discovery.json`.

A discovery document is a JSON object. The fields a client needs:

- `issuer` (string, required): must equal the issuer base URL the client was configured with.
- `authorization_endpoint` (string, required).
- `token_endpoint` (string, required).
- `jwks_uri` (string, required): where to fetch the signing key set. Never hardcoded by a
  client: always read from discovery, since centarisone may move it.

Two more fields are read when present: `revocation_endpoint` and `end_session_endpoint`.

Every endpoint must have the origin of `issuer`: the same scheme, host and port. A document that
names another origin is refused, because codes, refresh tokens and client secrets go to these
addresses.

Comparing `issuer` with the configured issuer is done by the caller that fetched the document,
before it uses any other field. The two are equal as strings, except for one `/` at the end.

Unknown fields are ignored (forward compatible). A document missing any of the four required
fields is a parse error: the client must not fall back to a guessed URL.

## Cases

Each case in `testcases/discovery.json` gives a `document` (raw JSON) and either the expected
parsed `issuer`/`authorization_endpoint`/`token_endpoint`/`jwks_uri` (and the two optional fields
where the case names them), or `error: true` when the
document must be rejected.
