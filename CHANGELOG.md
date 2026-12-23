# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [8.0.8] - 2026-12-23

### Changed

- Base image updated to `bfren/nginx` [9.1.4](https://github.com/bfren/docker-nginx/blob/v9.1.4/CHANGELOG.md), which
  includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.

## [8.0.7] - 2026-12-21

### Changed

- Base image updated to `bfren/nginx` [9.1.3](https://github.com/bfren/docker-nginx/blob/v9.1.3/CHANGELOG.md),
  which moves to Nushell 0.118.0 - your own Nushell scripts may need changes. nginx stays on 1.30.9.

### Security

- From the new base: the `www` user can no longer change what the nginx master process, which runs as root, loads
  ([docker-nginx#229](https://github.com/bfren/docker-nginx/issues/229)). `/etc/nginx` belongs to `root:www` instead of
  `www:www`, including files you mount there (e.g. in `/etc/nginx/custom`). `www` can still read them, but anything of
  yours that changes them as `www` must now do it as root.

## [8.0.6] - 2026-12-16

### Security

- Base image updated to `bfren/nginx` [9.1.2](https://github.com/bfren/docker-nginx/blob/v9.1.2/CHANGELOG.md), and
  nginx to 1.30.9 (build `1.30.9-r0`), which fixes six vulnerabilities. The new base also moves to Alpine 3.25.1 and
  fixes a use-after-free in BusyBox `awk` (CVE-2026-38753).

## [8.0.5] - 2026-12-09

### Changed

- Base image updated to `bfren/nginx` [9.1.1](https://github.com/bfren/docker-nginx/blob/v9.1.1/CHANGELOG.md),
  which moves from Alpine 3.24 to 3.25. nginx stays on 1.30.8, now build `1.30.8-r4`.

## [8.0.4] - 2026-12-03

### Changed

- Base image updated to `bfren/nginx` [9.0.5](https://github.com/bfren/docker-nginx/blob/v9.0.5/CHANGELOG.md),
  and nginx to 1.30.8 (build `1.30.8-r1`).

## [8.0.3] - 2026-11-25

### Added

- `docker-compose.yml` - the Quickstart example as a file you can copy.

### Changed

- Base image updated to `bfren/nginx` 9.0.4, which updates nginx to 1.30.7 and moves to `bfren/alpine-s6` 7.0.3 - see
  the [Nginx changelog](https://github.com/bfren/docker-nginx/blob/main/CHANGELOG.md).

### Fixed

- README: the "Building on this image" Dockerfile was missing the `BF_IMAGE` and `BF_VERSION` build arguments,
  so `bf-install` failed when you followed it.
- The image builds again - it installed Alpine's `nginx-mod-http-dav-ext` package `1.30.6-r0`, which Alpine replaced
  with `1.30.7-r0`.

## [8.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/nginx` 9.0.2, which moves to `bfren/alpine-s6` 7.0.2 and Nushell 0.117.0 - your own
  Nushell scripts may need changes - see the
  [Nginx changelog](https://github.com/bfren/docker-nginx/blob/main/CHANGELOG.md).

## [8.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/nginx` 9.0.1, which moves to Alpine 3.24.4 (with security fixes) and rebuilds BusyBox,
  figlet and Nushell - see the
  [Nginx changelog](https://github.com/bfren/docker-nginx/blob/main/CHANGELOG.md).

## [8.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/nginx` 9.0.0 - see the
  [Nginx changelog](https://github.com/bfren/docker-nginx/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

[8.0.8]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.7...v8.0.8
[8.0.7]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.6...v8.0.7
[8.0.6]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.5...v8.0.6
[8.0.5]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.4...v8.0.5
[8.0.4]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.3...v8.0.4
[8.0.3]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.2...v8.0.3
[8.0.2]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.1...v8.0.2
[8.0.1]: https://github.com/bfren/docker-nginx-webdav/compare/v8.0.0...v8.0.1
[8.0.0]: https://github.com/bfren/docker-nginx-webdav/compare/v7.3.4...v8.0.0
