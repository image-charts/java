# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Breaking for Java 6 and 7:** the SDK now requires Java 8 or later. On an older runtime, stay on the previous release.

### Security

- `org.json:json` updated to 20260719, which fixes CVE-2023-5072 and CVE-2026-59171.

### Fixed

- `toDataURI()` no longer fails on Java 9 or later, and its result no longer contains line breaks.

### Added

- Changelog tracking, starting from this release.
