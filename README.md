# Omnisend for Formidable Forms Add-On

WordPress add-on plugin that connects Formidable Forms submissions to [Omnisend](https://www.omnisend.com/) so form contacts can be synced for email and SMS marketing.

WordPress.org plugin: https://wordpress.org/plugins/omnisend-for-formidable-forms-add-on/

## Requirements

- WordPress 4.7 or later
- PHP 7.4 or later
- [Formidable Forms](https://wordpress.org/plugins/formidable/)
- [Omnisend](https://wordpress.org/plugins/omnisend/) plugin (installed, active, and connected)

## Repository Structure

- `omnisend-for-formidable-forms-add-on/`: Distributable plugin source
  - `class-omnisend-formidableformsaddon-bootstrap.php`: Plugin bootstrap entrypoint
  - `includes/`: Formidable Forms actions, mappers, providers, services, templates, and validators
  - `css/`, `js/`: Frontend and admin assets
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets

## Development

### PHP Linting

PHP code follows [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) configured in `phpcs.xml`.

```shell
composer install
./vendor/bin/phpcs -s omnisend-for-formidable-forms-add-on
```

To auto-fix coding standard issues:

```shell
./vendor/bin/phpcbf omnisend-for-formidable-forms-add-on
```

## License

GPLv3 or later. See `omnisend-for-formidable-forms-add-on/readme.txt` for details.
