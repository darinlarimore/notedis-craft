# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- The widget now comes from the `daringdesigns/notedis-widget` Composer package
  instead of a copy bundled in this plugin. In `local` mode the plugin publishes
  the whole built widget — the script, pinned-comment mode, every language, and
  the bundled ua-parser and modern-screenshot — and sets `assetBaseUrl` to the
  published directory, so the widget loads its companion files from your own
  server and never reaches a third-party CDN. `cdn` mode is unchanged.

## [1.1.0] - 2026-12-03

### Changed
- Bundled `widget.js` updated to the current Notedis widget (shorter restyled form, readable fields on dark sites, quiet console unless `debug` is on, optional page capture without the screen-share prompt)

## [1.0.0] - 2024-11-22

### Added
- Initial release
- Automatic widget injection on all pages
- Plugin settings page in Craft CMS control panel
- Site key configuration (required)
- API endpoint configuration
- Button position selection (bottom-right, bottom-left, top-right, top-left)
- Button color customization
- Logged-in users only option
- Show in control panel option
- Widget source selection (local or CDN)
- Support for Craft CMS 4.x and 5.x
- PHP 8.0.2+ compatibility
- Proper input validation and sanitization
- Privacy notice in settings
- Comprehensive documentation

### Security
- Follows Craft CMS security best practices
- All settings validated and sanitized
- All output properly escaped
- Secure storage of site keys in project config
