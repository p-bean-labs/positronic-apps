# Percival 0.2.1

Linux x86-64 installer assets for the image that was pushed without a rebuild.

| Asset | SHA-256 |
|---|---|
| `install-percival.sh` | `9ce9a51f83a79b831f0e4624dd8f24296906f69d4fc8591711ec4046d81c4518` |
| `install-percival.ps1` | `976a8bc2f7cdadc9c9ed3a7a121d74ac051faa165bf69b407e823403c1a3cc54` |
| `percival-install-bundle.tar.gz` | `1929cf2e48ff1b226eecfba3287d335cdd79c87e5365d9681c1dfc2dad6d0efd` |

The bundle records product revision `51c3375482e927517ca21b217a24001b24e794c8`, IaC revision `5822aaa2337474f51b0f46a521191c27c8411dcf`, and image `docker.io/pbeanlabs/percival:0.2.1-51c3375@sha256:b189697084adc39aa55fc92fd0b9608f1fb128e21e4635c7b2b4cbcc982f423f` for `linux/amd64`.

Docker Desktop on Mac Apple Silicon and on Windows 11 was not part of this release. The PowerShell script is published with that host homologation still open.

Download each asset from this release, compute SHA-256, and compare it with the table above before running it. The bundle attestation is `percival-install-bundle.tar.gz.attestation.jsonl`, signed by `.github/workflows/attest-bundle.yml` at `refs/tags/v0.2.1`.
