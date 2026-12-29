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
names another origin is refused, and so is one whose host is not plain ASCII, because codes, refresh tokens and client secrets go to these
addresses.

Comparing `issuer` with the configured issuer is done by the caller that fetched the document,
before it uses any other field. The two are equal as strings, except for one `/` at the end.

An SDK reads the document on the first call that needs it, not when a client is made, so that an
application can start while CentarisOne is down. It keeps the document for 1 hour. When reading it
again fails, it goes on with the old one and tries again after a minute. One caller reads it again;
the others use the old one meanwhile. A token check needs the document only to fetch keys, so with
keys that are still fresh it neither reads nor waits for it.

The issuer is `https`. Plain `http` is accepted for `127.0.0.1`, `[::1]` and `localhost` only. This
holds for everything that takes an issuer: both sign-in clients, the token check and the permission
check.

Unknown fields are ignored (forward compatible). A document missing any of the four required
fields is a parse error: the client must not fall back to a guessed URL.

## Cases

Each case in `testcases/discovery.json` gives a `document` (raw JSON) and either the expected
parsed `issuer`/`authorization_endpoint`/`token_endpoint`/`jwks_uri` (and the two optional fields
where the case names them), or `error: true` when the
document must be rejected.
