# Changelog

All notable changes are recorded here, in the shape of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Release pages with composers and performers, each with an optional role such as arranger or conductor, a description, store rows and optional extras.
- Official store icons in colour and mono, with light and dark themes.
- Custom links, a configurable store order and a switchable attribution line.
- Resized covers and a social preview image, made with ImageMagick, cached in Jekyll's cache folder by content so a fresh checkout does not render them again.
- Lowercase addresses for every release, a 404 page that retries an address in lowercase, and a root redirect.
- Validation that fails the build with every problem in a config or release file.
