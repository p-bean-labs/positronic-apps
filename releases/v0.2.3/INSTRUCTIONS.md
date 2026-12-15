# Percival 0.2.3

The installer validates the state and `Work` bind declarations before checking
the effective Compose configuration. It accepts the Ubuntu 24.04 Compose
package's omission of `create_host_path: false` from normalized JSON when
the recipe declares that value explicitly. A preflight refusal preserves
existing installation records. After correcting the cause, use the same
installation ID and Docker target to resume.

| Asset | SHA-256 |
|---|---|
| `install-percival.sh` | `49e55c9b7dc9ea351f0abae271f77cdac372288810898f5ac187c20211314bfb` |
| `install-percival.ps1` | `4bf97973eb0da96582785cc9816f142e2341dcce0c002aaba2e0ac6520ed3ebe` |
| `percival-install-bundle.tar.gz` | `c5f69a6758372659f9799257545c3a330bc8ce419582b575d84feedf95e890be` |

The bundle records product revision `3b15a6fc8c7f6d6352a84c42b2b47c2c08c0d188`,
IaC revision `1440e211e7f557fb6eb54fa67154debc2556bb4f`, and image
`docker.io/pbeanlabs/percival:0.2.3-3b15a6f@sha256:d890bc5d6cab4f73bbcb22f02ae740609ebf4d588beda93eba2b1296c8831c0d`
for `linux/amd64`.

The installer requires Python 3.11 or newer, Docker Engine 28.0.0 or
newer with Linux containers, Compose with `config --format json`, and
GitHub CLI with `gh attestation verify` and its offline verification flags.
Docker Desktop qualification on macOS Apple Silicon and Windows 11 is pending.

Compare the downloaded asset hashes with the table above. The installer
verifies the bundle using the `percival-install-bundle.tar.gz.attestation.jsonl`
sidecar from `.github/workflows/attest-bundle.yml` at `refs/tags/v0.2.3`.
