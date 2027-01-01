# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.4.0] - 2027-01-01

### Changed

- Updated Ruby image to 4.1.0

### Fixed

- Added `libssl-dev` to the image so the `openssl` gem can compile
- Corrected the bundled rdoc cleanup, which now runs before Rails is installed

## [3.3.4] - 2026-11-22

### Changed

- Updated Ruby image to 4.0.10

## [3.3.3] - 2026-10-24

### Changed

- Updated Ruby image to 4.0.9

## [3.3.2] - 2026-10-23

### Changed

- Updated Ruby image to 4.0.8

## [3.3.1] - 2026-09-30

### Changed

- Updated Ruby image to 4.0.7

## [3.3.0] - 2026-08-14

### Changed

- Updated Node.js to 24 LTS (Krypton) for Maglev flavor

## [3.2.0] - 2026-08-08

### Changed

- Updated MaglevCMS to 3.1.0 (`~> 3.1.0`)

## [3.1.0] - 2026-07-24

### Changed

- Updated Ruby image to 4.0.6
- Loosened Rails pin to `~> 8.1` so generated apps track the latest 8.1.x patch release

### Added

- Daily automated dependency update check (`.claude/skills/daily-update-check`) that bumps upstream pins, verifies both flavors via `test.sh`, and cuts patch-level releases

## [3.0.0] - 2026-05-13

### Changed

- Updated Ruby image to 4.0.3 (pinned patch version)
- Updated MaglevCMS to 3.0.1 (major version — new `maglev:publish_site` step required)
- Dropped sed workaround for `maglev_client_javascript_tags` (now the canonical helper in 3.x)

### Added

- GitHub Actions CI workflow testing both flavors from scratch to browsable website
- Local `just-rails-8/test.sh` for end-to-end flavor testing

## [2.2.0] - 2026-03-24

### Security

- Updated Rails to 8.1.2.1 patching 10 CVEs (path traversal, XSS, DoS)

### Changed

- Updated MaglevCMS HyperUI Kit to 2.0
- Added VITE_RUBY_SKIP_COMPATIBILITY_CHECK for Vite compat workaround

## [2.1.0] - 2026-02-19

### Changed

- Updated Node.js to 22 LTS for Maglev flavor
- Updated Maglev HyperUI Kit to 1.3
- Improved full reset script

### Fixed

- RDoc warnings and Yarn installation for Maglev setup
- Vite build failure and Rails conflict prompts
- Maglev setup warnings and duplicate gem error

## [2.0.0] - 2026-01-06

### Changed

- Upgraded to Ruby 4.0 and Rails 8.1
- Upgraded MaglevCMS to 2.1.0 (official SQLite3 support)
- Improved project discoverability metadata

### Fixed

- README.md now preserved during Rails setup

## [1.2.0] - 2025-07-18

### Changed

- Upgraded MaglevCMS to 2.0.0 with SQLite3 support
- Simplified reset script — removed hard-coded Rails file list, uses git-based cleanup
- Enhanced project documentation

### Fixed

- .gitignore restored properly after reset
- README.md no longer overwritten by Rails generator residue
- .claude folder removed from git tracking

## [1.1.0] - 2025-05-05

### Changed

- Simplified setup and configuration — thanks to @henrikbjorn

## [1.0.1] - 2025-04-30

### Added

- Maglev CMS as second flavor (`JR8_FLAVOR=maglev`)

## [1.0.0] - 2025-04-28

### Added

- Initial release
- Containerized Rails 8 development environment with Docker Compose
- Vanilla Rails 8 with SQLite flavor
- Setup script for automatic Rails app generation
- Reset script for environment cleanup
- Database migration runs automatically on setup

[3.4.0]: https://github.com/mkyed/just-rails-8/compare/v3.3.4...v3.4.0
[3.3.2]: https://github.com/mkyed/just-rails-8/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/mkyed/just-rails-8/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/mkyed/just-rails-8/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/mkyed/just-rails-8/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/mkyed/just-rails-8/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/mkyed/just-rails-8/compare/v2.2.0...v3.0.0
[2.2.0]: https://github.com/mkyed/just-rails-8/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/mkyed/just-rails-8/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/mkyed/just-rails-8/compare/v1.2.0...v2.0.0
[1.2.0]: https://github.com/mkyed/just-rails-8/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/mkyed/just-rails-8/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/mkyed/just-rails-8/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/mkyed/just-rails-8/releases/tag/v1.0.0
