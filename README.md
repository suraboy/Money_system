# Money System

This repository contains the public entry point and front-end assets for a Laravel money management application. The Laravel application itself lives outside this checkout.

## What is included

| Path | Purpose |
| --- | --- |
| [index.php](index.php) | Loads Laravel and passes incoming requests to the application. |
| [assets/](assets/) and [images/](images/) | Static files used by the web interface. |
| [.htaccess](.htaccess) and [web.config](web.config) | Web server configuration for Apache and IIS. |
| [life_boy.sql](life_boy.sql) | SQL dump for review before local database setup. |

## Local setup requirements

[The PHP entry point](index.php) loads two files relative to its own directory:

- `../money_laravel/bootstrap/autoload.php`
- `../money_laravel/bootstrap/app.php`

To run the application, obtain the matching Laravel project and place it in a sibling directory named `money_laravel`. Use that project's dependency manifest and environment configuration to set up PHP and the database. This checkout alone cannot serve the application.

## Database safety

Review the SQL dump before importing it into an isolated development database. Keep the dump outside the web server's document root and serve only the files the application needs.
