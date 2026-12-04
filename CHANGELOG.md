# Changelog

All notable changes to `subreg-api-client` will be documented in this file.

## 1.9.0 - 2026-12-04

### Added

- Laravel 13 support: `illuminate/contracts` allows `^13.0`. Laravel 11 and 12 stay supported.

### Maintenance

- The test matrix runs on Laravel 13, 12 and 11 (PHP 8.3 and 8.4).
- PHPStan runs again with PHPStan 2; a dead `SoapFault` catch in `login()` is gone.
