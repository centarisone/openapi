# Auth contract

The behavior that every Centarisone SDK shares, and the test vectors that each must pass. This folder is its only source. Moved from `centarisone-auth/spec` at commit `71254bf`.

Version: 0.4.0

| Folder | Holds |
| --- | --- |
| `core/` | Discovery ([discovery.md](core/discovery.md)), the key cache ([jwks-cache.md](core/jwks-cache.md)) and signatures ([jwt-verify.md](core/jwt-verify.md)) |
| `verify/` | Access tokens ([access-token.md](verify/access-token.md)), ID tokens ([id-token.md](verify/id-token.md)) and the permission check ([authz-check.md](verify/authz-check.md)) |
| `pkce/` | The PKCE challenge ([pkce-challenge.md](pkce/pkce-challenge.md)), sign-in from a program on the person's machine ([pkce-flow.md](pkce/pkce-flow.md), [redirect-uri.md](pkce/redirect-uri.md)) and from a web application ([web-client.md](pkce/web-client.md)) |

## Rules

- Change the Markdown first, then the vectors, then the version above. Every SDK then takes the new files in one reviewed change.
- Each SDK keeps a copy with SHA-256 checksums and the commit of this repository. Its tests read that copy and fail when a checksum does not match.
- The keys in the vectors exist only to make them. The generators for the signed tokens are the examples in `centarisone-rust`.

## Versions

- 0.4.0: after the first security and code reviews. Made-up key IDs no longer cause a fetch each. `iss`
  is required on the callback, and an attempt belongs to one client. `https` everywhere. Discovery is
  read on first use and again every hour. `nbf`, `crit`, padding and numbers without a value are
  refused. The rules for claims that are absent or of a wrong type are written down.
- 0.3.0: ID tokens are checked for issuer, audience, expiry and subject, not only signature and nonce. Endpoints must be on the issuer's origin. Sign-in for web applications.
- 0.2.0: the envelope of the permission check has `type` and lowercase codes.
- 0.1.0: first version.
