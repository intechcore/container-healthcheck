# Changelog

All notable changes to this project are recorded here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- Only the CI run for the head of `main` updates the Trivy tracking issue. A duplicate issue is closed.

## [0.1.6] - 2026-12-11

- Maintenance release: dependency and CI updates.

## [0.1.5] - 2026-11-19

- Maintenance release: dependency and CI updates.

## [0.1.4] - 2026-11-19

- Maintenance release: dependency and CI updates.

## [0.1.3] - 2026-10-21

- Maintenance release: dependency and CI updates.

## [0.1.2] - 2026-10-18

- Maintenance release: dependency and CI updates.

## [0.1.1] - 2026-10-09

### Security
- Built with Go 1.27.2, which fixes CVE-2026-78667 and CVE-2026-97031 in the standard library.
  Image scanners of every image that carries the binary report them for 0.1.0.

## [0.1.0] - 2026-10-08

### Added
- The `container-healthcheck` binary: asks a service on loopback whether it is healthy, over plain
  HTTP or over HTTPS that it verifies against the certificate the server is configured with.
  Client certificates for mTLS, configuration by flags or environment, exit codes 0, 1 and 2.
- The image `ghcr.io/intechcore/container-healthcheck`, `FROM scratch`, to copy the binary from.
- Releases for `linux/amd64` and `linux/arm64`: the image, the static binaries, SPDX SBOMs,
  checksums and signed build provenance, checked with `gh attestation verify`.
- A Go update releases a patch automatically, and a weekly govulncheck checks the latest release.
