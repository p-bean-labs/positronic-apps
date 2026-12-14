# positronic-apps

Publication repository for Percival bundles.

`.github/workflows/attest-bundle.yml` attests a release asset and uploads the
Sigstore bundle as `<asset>.tar.gz.attestation.jsonl` on the same tag. Tags
`v0.0.1` and `v0.0.2` are attestation probes, not Percival product releases.
`v0.2.1` and `v0.2.2` publish the Percival installer scripts and schema 2 bundle.
