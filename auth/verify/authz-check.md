# Authz check

A thin client for `POST /api/v1/authz/check`, for conditional/policy decisions a plain claim
check can't make. Every language passes `testcases/authz-check.json`.

Spec version: 0.2.0

- 0.2.0: the `voc-http` envelope gains a `type` field and `code` is lowercase (`success`,
  `unauthorized`, `forbidden`; was `SUCCESS`, `UNAUTHORIZED`, `FORBIDDEN`). The test vectors in
  `testcases/authz-check.json` changed with it. The decision shape in `data` is unchanged.
- 0.1.0: first version.

Request: `Authorization: Bearer <user access token>`, JSON body
`{"permission", "resource": {"type", "id", "attributes"}, "context"}`. `resource` and `context` may be
left out.

A token that is empty, or holds anything but visible ASCII, is `unauthorized` without a request.

Response: a `voc-http`-style envelope wraps the decision in `data`. Both an allow and a deny
are HTTP `200`:

```json
{ "type": "success", "code": "success", "message": "Request successful", "data": { "allowed": true, "reason": "role", "by": "manager" }, "errors": [] }
```

- `data.allowed`: `bool`.
- `data.reason`: one of `role`, `policy`, `denied_by_policy`, `no_grant`.
- `data.by`: the role key or policy name when `reason` is `role`, `policy` or `denied_by_policy`;
  absent for `no_grant`. An answer is not refused over it.
- The answer is a decision only when `type` and `code` are `success`, `allowed` is a boolean, and the
  two agree: `role` and `policy` allow, `denied_by_policy` and `no_grant` deny. Anything else is
  `unexpected`.
- A denial must not look like a yes in the language: a decision itself is not usable as a condition,
  only its `allowed`, where the language lets the SDK say so.

Non-200 is never a decision, always a rejection of the *call itself*:

- `401`: the bearer token is invalid or expired.
- `403`: the token has no organization selected, or access to that organization has ended.
- Anything else (5xx, a malformed envelope): an unexpected-response error, not a `Decision`.

## Cases

Each case in `testcases/authz-check.json` gives the HTTP `status` and raw `body` the server
returned, and either `outcome: "decision"` with the expected `allowed`/`reason`/`by`, or
`outcome: "rejected"` with a `reason` of `unauthorized` (401), `forbidden` (403), or
`unexpected` (anything else, including a 200 whose envelope doesn't parse).
