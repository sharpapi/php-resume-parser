# Changelog

All notable changes to `sharpapi/php-resume-parser` will be documented in this file.

## 1.1.0 - 2026-12-23

- Allow Guzzle 8 (`guzzlehttp/guzzle` `^7.8.2|^8.0`), so the package installs in a new Laravel 13 app without downgrading Guzzle.
- Docs: added a Links section with the product page, related APIs and the company behind SharpAPI.

## 1.0.0 - 2025-12-17
- Initial release: Pure PHP client for SharpAPI Resume/CV Parser.
- Provides `ResumeParserClient` with `parseResume()` and supports polling via core client.
- Added README with Laravel Integration note.
