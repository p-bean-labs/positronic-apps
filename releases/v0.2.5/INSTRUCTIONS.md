# Percival 0.2.5

This bundle installs the same qualified image and Linux x86-64 terminal client
as release 0.2.4. It does not replace `releases/v0.2.4/`. The image tag is
`0.2.5-3b15a6f` and the OCI digest is unchanged. The installer adds a refusal:
a recorded candidate is not treated as activated when the running gateway binds
a different projects directory from the recipe.

| Asset | SHA-256 |
|---|---|
| `install-percival.sh` | `cfea33ac3f2d1c2343df475a7ebff720769ed88977c580263eb88d37cf8177bf` |
| `install-percival.ps1` | `3454d484f4d761a5486a8ee1349d2092f4b73efb8e70d5a333f582e5cf8fe5db` |
| `percival-install-bundle.tar.gz` | `87caf31620e4014762acb96ae6f41627d64baf3c6d1b641d7860107db7d936aa` |

The bundle records product revision `3b15a6fc8c7f6d6352a84c42b2b47c2c08c0d188`,
IaC revision `213c6c7da4609bedd1eb71d1a7d95b6866e0d72d`, and image
`docker.io/pbeanlabs/percival:0.2.5-3b15a6f@sha256:d890bc5d6cab4f73bbcb22f02ae740609ebf4d588beda93eba2b1296c8831c0d`
for `linux/amd64`. The embedded image contract remains `product_version=0.2.3`.
The client ELF SHA-256 is
`2c384fbe7fa97b493305d8060c8012a6c18add53023ff23a25adee2746fb0172`,
built from client revision `5c7db6ab4a719d175371f3939b666668d23b28f0`.

The installer requires Python 3.11 or newer, Docker Engine 28.0.0 or newer
with Linux containers, Compose with `config --format json`, and GitHub CLI
with `gh attestation verify` and its offline verification flags.

Compare the downloaded asset hashes with the table above. The installer
verifies the bundle using the `percival-install-bundle.tar.gz.attestation.jsonl`
sidecar from `.github/workflows/attest-bundle.yml` at `refs/tags/v0.2.5`.

macOS and Windows have not been exercised with this release. The unchanged
image still contains `CVE-2026-60002`; this release does not fix or waive it.
This publication does not change the product page or an existing host
installation.
