# PHP

## Cursor Cloud specific instructions

This repository is currently a placeholder: it only contains `README.md` (declaring the
project language as PHP) with no application code, `composer.json`, source files, or tests yet.

### Environment
- PHP CLI (`php`, currently 8.3) is installed via the update script. Verify with `php -v`.
- Composer is **not** installed (there is no `composer.json` to consume). If/when a
  `composer.json` is added, install Composer and run `composer install` (and extend the
  update script accordingly).

### Running / testing (until real app code exists)
- Run a script: `php path/to/file.php`
- Start the built-in dev web server (for a web app): `php -S 127.0.0.1:8080 -t <docroot>`
  then hit it with `curl http://127.0.0.1:8080/`.
- There is no lint or test tooling configured yet. When code is added, wire up tooling such
  as `phpunit` (tests) and `php -l` / `phpcs` / `phpstan` (lint/static analysis) as needed.
