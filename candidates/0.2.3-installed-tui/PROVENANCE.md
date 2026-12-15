# Percival 0.2.3 installed-TUI candidate

This directory is the unpublished schema 2 bundle that binds the Linux x86-64
client to the image qualified with it. It does not replace
`releases/v0.2.3/`, and it has no tag, GitHub release, or Sigstore sidecar.
Promotion stays in plan 13 phase 5.

| Field | Value |
|---|---|
| Bundle SHA-256 | `143307a50143d15e4767835f9e41fed6dc85d5da916dee75eb30ba67b919cf27` |
| Product revision | `3b15a6fc8c7f6d6352a84c42b2b47c2c08c0d188` |
| IaC revision | `71b917c0d69a151bce883baa9428fbf4e13602f2` |
| Client repository | `p-bean-labs/percival` |
| Client revision | `5c7db6ab4a719d175371f3939b666668d23b28f0` |
| Client package version | `0.1.0` |
| Platform | `linux/amd64` |
| Client binary SHA-256 | `2c384fbe7fa97b493305d8060c8012a6c18add53023ff23a25adee2746fb0172` |
| Client archive SHA-256 | `14e440b1e00c9d813c2158502e20ff45400dde753b0239c4476e14f891048791` |
| OCI reference | `docker.io/pbeanlabs/percival:0.2.3-3b15a6f@sha256:d890bc5d6cab4f73bbcb22f02ae740609ebf4d588beda93eba2b1296c8831c0d` |

`client/bundle.json` records that OCI digest. A Docker image ID is not the pin.
The archive was packed by `scripts/package_bundle.py` from
`positronic-bean-IaC` at the IaC revision above. The client archive is the
`tui/scripts/package-release.py` zip built with Bun 1.4.4.

On 2026-12-15 the compiled client logged into a disposable container of that
pinned image, opened the terminal UI, and exited with status 0. The gateway
had no model provider, so this check does not qualify a reply, a clean host,
or SSH.
