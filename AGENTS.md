# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

WordPress add-on plugin integrating Formidable Forms with Omnisend via the core Omnisend plugin's `Omnisend\SDK\V1` PHP SDK.

## Repository Layout

- `omnisend-for-formidable-forms-add-on/`: Distributable WordPress plugin directory
  - `class-omnisend-formidableformsaddon-bootstrap.php`: Plugin header and bootstrap
  - `includes/Actions/`: Formidable Forms action handlers
  - `includes/Mapper/`, `includes/Provider/`, `includes/Service/`: Data mapping, providers, and services
  - `includes/Templates/`, `includes/Validator/`: Admin form templates and validation
  - `css/`, `js/snippet.js`: Frontend and admin assets
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets
- `phpcs.xml`: PHPCS ruleset based on WordPress Coding Standards

## Commands

Run from the repository root:

- Install dev dependencies: `composer install`
- Lint PHP: `./vendor/bin/phpcs -s omnisend-for-formidable-forms-add-on`
- Auto-fix PHP style: `./vendor/bin/phpcbf omnisend-for-formidable-forms-add-on`
- Validate Composer files: `composer validate --strict`

## Conventions and Gotchas

- Maintain PHP 7.4+ and WordPress 4.7+ compatibility.
- Prefer running `./vendor/bin/phpcs -s omnisend-for-formidable-forms-add-on` directly after `composer install` rather than `./lint.sh` (which runs `composer update` and uses a relative parent path).
- Always guard calls to the core Omnisend plugin (`Omnisend\SDK\V1\Omnisend`) and Formidable Forms so the site does not fatal if either dependency is inactive or disconnected.
- Follow WordPress security practices: sanitize inputs, escape outputs, verify nonces and capabilities.
- Keep changes focused and minimal. Never commit secrets or credentials.
