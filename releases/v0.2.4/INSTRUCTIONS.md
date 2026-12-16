# Percival 0.2.4

This bundle installs the same qualified image and Linux x86-64 terminal client
as the unpublished 0.2.3 candidate. It does not replace `releases/v0.2.3/`.
The image tag is `0.2.4-3b15a6f` and the OCI digest is unchanged.

| Asset | SHA-256 |
|---|---|
| `install-percival.sh` | `b5689bdb8f4ed00b6624ccb589dd4ed0a997b054679136e8ace5dee4aa451c96` |
| `install-percival.ps1` | `9eba15c0ba761ca0e3bb9a62b900609d482a2fe1f001247d471eaaec1045e55a` |
| `percival-install-bundle.tar.gz` | `fe9140f68f7b3a7f6a7239d23add1d6dff83b615d0a849b080fc95380b520645` |

The bundle records product revision `3b15a6fc8c7f6d6352a84c42b2b47c2c08c0d188`,
IaC revision `760a79b6bd2cabceecf5ef33895abff14d5cac5d`, and image
`docker.io/pbeanlabs/percival:0.2.4-3b15a6f@sha256:d890bc5d6cab4f73bbcb22f02ae740609ebf4d588beda93eba2b1296c8831c0d`
for `linux/amd64`. The client ELF SHA-256 is
`2c384fbe7fa97b493305d8060c8012a6c18add53023ff23a25adee2746fb0172`.

The installer requires Python 3.11 or newer, Docker Engine 28.0.0 or newer
with Linux containers, Compose with `config --format json`, and GitHub CLI
with `gh attestation verify` and its offline verification flags.

Compare the downloaded asset hashes with the table above. The installer
verifies the bundle using the `percival-install-bundle.tar.gz.attestation.jsonl`
sidecar from `.github/workflows/attest-bundle.yml` at `refs/tags/v0.2.4`.
