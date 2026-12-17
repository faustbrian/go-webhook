# Release and verification record

[Documentation index](README.md)

## Historical v1 publication

`v1.0.0` was published on 2026-08-26. The published
[GitHub release](https://github.com/faustbrian/go-webhook/releases/tag/v1.0.0)
records the released module version. Its final candidate passed the complete
repository gate, module verification, production statement coverage, race and
fuzz targets, the independent Python fixture, workflow lint, and vulnerability
scanning.

No critical, high, or medium finding remained open at publication. The generic
SHA-256 and SHA-512 schemes had independent vectors, and the provider matrix
intentionally claimed no provider preset without authoritative conformance
evidence.

`v2.0.0` was published on 2026-09-28 with a signed tag at main commit
`9949ac4e8709672520312155b86c726b6f30e2b6` and a
[GitHub release](https://github.com/faustbrian/go-webhook/releases/tag/v2.0.0).
Its `/v2` module and import paths require Go 1.27.0.

Version `v3.0.0` was published on 2026-10-08 from commit
`30ecbd4b16cf90b24c6d729f8aaa731d3c3d465f`; its
[GitHub release](https://github.com/faustbrian/go-webhook/releases/tag/v3.0.0)
records the `/v3` module and Outbox v2 migration.

For `v3.0.1`, require a green exact-main repository gate and release rehearsal,
a signed tag at that main commit, seven source assets with signed
checksums, a public GitHub release, and a clean public-proxy consumer using
the `/v3` import path. Exercise the selected queue and telemetry composition
seams and retain their [adoption caveats](integrations.md). Source delivery
or a local compatibility check alone is not a release verdict.

## Release verification commands

Release evidence is collected from a clean final tree with:

```sh
scripts/check.sh
scripts/check-format.sh
scripts/check-coverage.sh
scripts/check-safety.sh
go mod verify
git status --porcelain=v1
```

`scripts/check.sh` runs vet, glippy, gosec, race-enabled tests and
vulnerability scanning; the other scripts check formatting, meaningful 100%
production coverage and `GO-SAFETY-1`. GitHub Actions also runs executable
documentation, conformance, independent interoperability, fuzz smoke, secret
scanning and the API compatibility check.

## Verdict criteria

The verdict is `GO` only when all commands exit zero, the worktree is clean,
the changelog moves the planned scope under the release version, no
critical/high/medium finding is open, and provider claims exactly match the
provider matrix. Otherwise it is `NO-GO`.

Residual risks are operator-owned secret quality and rotation, durable store
availability and tenant scoping, application-side idempotency and payload
validation, and explicit weakening through private SSRF allow prefixes. The
module makes no exactly-once claim.
