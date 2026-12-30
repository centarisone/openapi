# CentarisOne OpenAPI

The single source of truth for the CentarisOne HTTP API contract.

The contract lives in [`openapi.yaml`](./openapi.yaml) (OpenAPI 3.1.0). SDKs, the
Terraform provider, and the CLI generate from this file.

## Use the contract

| Item | Value |
| --- | --- |
| Raw spec URL | `https://raw.githubusercontent.com/centarisone/openapi/main/openapi.yaml` |
| Base URL | `https://api.centarisone.com` |
| Auth | `Authorization: Bearer <token>` |

`openapi.yaml` is generated from the core server (`centarisone`) with
`cargo run --bin export_openapi -- public ../openapi/openapi.yaml`. Do not edit
`openapi.yaml` by hand; change the server and regenerate it.

## Auth contract

[`auth/`](./auth/README.md) holds how SDKs sign people in and check tokens, with test vectors that
every SDK passes. It is written by hand and is the only source of these rules.

## API keys

| Prefix | Use |
| --- | --- |
| `sk_test_` | Test secret keys. No production data. |
| `sk_live_` | Live secret keys. Real data. |

Both key types use the same host (`https://api.centarisone.com`). The prefix
selects the data set.

## Import the spec

Point the tool at the raw spec URL, or at a local checkout of `openapi.yaml`.

- **Postman:** Import, then Link or File, then the raw spec URL.
- **Bruno:** Create collection, then Import, then OpenAPI, then the raw spec URL.
- **Insomnia:** Import, then From URL, then the raw spec URL.

The same file feeds SDK generators and mocks.

## Reference page

`index.html` renders the contract with Scalar from a CDN. Open it over a local
static server, because the browser blocks `file://` fetches:

```sh
npx --yes serve .
```

Then open the printed URL.

## Lint

```sh
npx --yes @redocly/cli@2.99.0 lint openapi.yaml
```

CI runs the same command on every pull request and on a push to `main` that
changes `openapi.yaml`.

## Releases

Releases use release-please with the `simple` release type. The manifest starts
at `0.1.0`.

To follow changes, select **Watch**, then **Custom**, then **Releases** on the
GitHub repository page.

## Ecosystem

| Repository | Language | Consumes the contract |
| --- | --- | --- |
| `centarisone-go` | Go | Yes |
| `centarisone-ts` | TypeScript | Yes |
| `centarisone-python` | Python | Yes |
| `centarisone-rust` | Rust | Yes |
| `centarisone-ruby` | Ruby | Yes |
| `terraform-provider-centarisone` | Go (Terraform) | Yes |
| `centarisone-cli` | Go | Yes |

A push to `main` that changes `openapi.yaml` runs release-please and sends an
`openapi-updated` repository dispatch to the Go, Terraform, and CLI repos. The
other SDK repos join the fanout when they exist.

## Layout

```text
.
├── .github/workflows/dispatch.yml   # release-please and SDK fanout
├── .github/workflows/lint.yml       # Redocly lint
├── .release-please-manifest.json
├── auth/                            # sign-in and token rules, with vectors
├── index.html                       # Scalar reference page
├── openapi.yaml                     # the contract
├── README.md
└── release-please-config.json
```
