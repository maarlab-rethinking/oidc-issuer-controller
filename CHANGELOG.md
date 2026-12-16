# Changelog

All notable changes are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.2] - 2026-12-17

### Security
- Built with Go 1.27.5, which carries security fixes to `net/http`, `encoding/json`, `mime` and
  `mime/multipart`. The controller serves its metrics and probes over `net/http` and decodes JSON
  from the clusters' API servers and the public issuer URL.

### Changed
- Built with the Kubernetes 0.37.4 client libraries and the AWS SDK for Go v2 1.49.1.

## [0.1.1] - 2026-12-16

### Security
- `golang.org/x/net` v0.65.0 fixes GO-2026-7051: crafted host names could make the IDNA
  processing of `net/http` burn CPU, and the controller reaches it when it fetches the public
  issuer URL to check it is served. Every image up to 0.1.0 carries the vulnerable version.

### Added
- The image is signed with Sigstore keyless signing and carries an SBOM and SLSA provenance. See
  `RELEASE.md` for the `cosign verify` command.

### Changed
- Built with Go 1.27.4, the Kubernetes 0.37.3 client libraries, controller-runtime 0.25.3 and
  the AWS SDK for Go v2 1.48.2.
- CI builds with the newest patch release of Go 1.27 instead of the `go` directive, and
  govulncheck also runs daily.

## [0.1.0] - 2026-10-14

### Added
- `ServiceAccountIssuer`: publishes a cluster's ServiceAccount issuer discovery document and JWKS
  to an S3-compatible bucket served on the issuer's public host, reading the cluster either with
  the controller's own ServiceAccount or through a kubeconfig Secret.
- Refusal to publish a cluster that declares another issuer, or a `jwks_uri` off the issuer's host.
- Verification that the public URLs serve what was written (`Served`), with `spec.verifyServed` to
  turn it off.
- Conditions for each step (`SourceRead`, `Published`, `Served`, `Ready`) and Events on transition.
- Helm chart with the CRD and per-namespace Secret access, or none with
  `rbac.namespacedSecretAccess=false` for Secrets granted by name.
- Refusal of kubeconfigs with exec or auth-provider plugins, file paths, a proxy, impersonation,
  plain HTTP or disabled TLS verification (`KubeconfigUnsafe`).

[Unreleased]: https://github.com/maarlab-rethinking/oidc-issuer-controller/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/maarlab-rethinking/oidc-issuer-controller/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/maarlab-rethinking/oidc-issuer-controller/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/maarlab-rethinking/oidc-issuer-controller/releases/tag/v0.1.0
