# Percival 0.2.2

Linux x86-64 installer assets for the image that was pushed without a rebuild.

| Asset | SHA-256 |
|---|---|
| `install-percival.sh` | `c85c6c8679a5d1dd9635ee745c1ac1c0abb9e445e714ae67ab9e6a558b4e208b` |
| `install-percival.ps1` | `91f687e03fc7950ba391cc816905f87513af835000c12bf9df1f73232aaf322b` |
| `percival-install-bundle.tar.gz` | `c543996b97267220a3a91568f40e4162a81d7030d7e2ab51aad95637d48cee04` |

The bundle records product revision `4fd3fbf047f8b030f340f95dbe721b25f48c6a5d`, IaC revision `0a329ecbcefe7daabe08441a68c5b38fd816c89b`, and image `docker.io/pbeanlabs/percival:0.2.2-4fd3fbf@sha256:0cf3c326969e4981d5daffcf8faf6eddf7fe44f87927620212030d5f4e21f6d3` for `linux/amd64`.

This release adds `create_project`, the installer-injected project root at `/home/nanobot/Work`, and a read of the MCP Docker broker token before activation. A missing token is not an install failure. A token whose owner, group or mode does not match the gateway is refused and is left unchanged. An upgrade from `v0.2.1` is a compatible image swap; it prepares `Work` when that directory is absent.

Docker Desktop on Mac Apple Silicon and on Windows 11 was not part of this release. The PowerShell script is published with that host homologation still open.

Download each asset from this release, compute SHA-256, and compare it with the table above before running it. The bundle attestation is `percival-install-bundle.tar.gz.attestation.jsonl`, signed by `.github/workflows/attest-bundle.yml` at `refs/tags/v0.2.2`.
