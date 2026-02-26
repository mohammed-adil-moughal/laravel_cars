# AGENTS.md

## Cursor Cloud specific instructions

This is a **Laravel 8 REST API** for car dealership/inventory management. See `README.md` for API endpoint documentation.

### Services

| Service | How to run | Notes |
|---------|-----------|-------|
| Laravel dev server | `php artisan serve --host=0.0.0.0 --port=8000` | Main API at `http://127.0.0.1:8000` |
| MySQL | `sudo mysqld --user=mysql &` | Must be running before artisan commands |

### Key gotchas

- **MySQL in container**: The container's `policy-rc.d` blocks `service mysql start`. Start mysqld directly: `sudo mkdir -p /var/run/mysqld && sudo chown mysql:mysql /var/run/mysqld && sudo mysqld --user=mysql &` then wait a few seconds.
- **MySQL root auth**: Root user uses `mysql_native_password` with an empty password (matching `.env.example`). If you get auth errors, run: `sudo mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY ''; FLUSH PRIVILEGES;"`.
- **composer.lock vs PHP version**: The original `composer.lock` was generated for PHP 8.0. On PHP 8.1+, `composer install` fails. Use `composer update` on first setup (already done in the update script).
- **Pre-existing bug**: The `POST /api/car-brands` and `PATCH /api/car-brands/{id}` endpoints have a column name mismatch (controller uses `name`/`description` but DB columns are `brand_name`/`brand_description`). GET endpoints work fine.
- **Tests**: Run `php artisan test` (PHPUnit). Tests use the MySQL database by default (no SQLite override enabled in `phpunit.xml`).
- **Lint**: This project uses StyleCI (`.styleci.yml`) for code style — no local linter command is configured.
- **Database setup**: `php artisan database:create` creates the DB, then `php artisan migrate` and optionally `php artisan db:seed`.
