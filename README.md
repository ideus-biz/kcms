# KCMS Application

Project skeleton of a web application on **KCMS** — a hybrid of an application framework and a CMS running on top of Laravel 12.
Create a new project from it with Composer; the KCMS layer itself comes as the `kcms/package` dependency.

What KCMS is and what its modules give: see the package README, `vendor/kcms/package/README.md` (after installation).

## Requirements

- PHP 8.2+ with `ext-intl`, `ext-pdo_mysql`, `ext-xml`
- Composer 2
- MySQL 5.7+ / 8.x
- Access to the corporate Git server `bitbucket.ideus.biz`.

## Installation

### 1. Give Composer access to the corporate repository

```bash
composer config --global --editor --auth
```

Add the credentials:

```json
{
    "http-basic": {
        "bitbucket.ideus.biz": {
            "username": "username",
            "password": "password"
        }
    }
}
```

Other ways to authenticate: <https://getcomposer.org/doc/articles/authentication-for-private-packages.md#command-line-http-basic>

### 2. Create the project

```bash
composer create-project ideus-biz/kcms ./my-app
```

Composer downloads Laravel and the KCMS package, creates `.env` from `.env.example` and generates `APP_KEY`.

### 3. Check that it runs

```bash
cd ./my-app/public
php -S localhost:8080
```

Open <http://localhost:8080/>: the start page shows the same steps as below.

### 4. Configure the database

Create a database and set its credentials in `.env`:

```dotenv
DB_DATABASE=project
DB_USERNAME=user
DB_PASSWORD=secret
```

KCMS creates and alters tables itself (`ecr:sync`). Either give this user the rights to create and alter tables,
or add a second, administrative profile used for the structure sync only:

```dotenv
DB_ADMIN_USERNAME=admin_user
DB_ADMIN_PASSWORD=admin_secret
```

### 5. Install the KCMS entities and initial data

Run from the project root:

```bash
php artisan ecr:sync install     # create the tables of all built-in KCMS entities
php artisan db:seed KcmsInstall  # initial data, roles and the root account
```

`KcmsInstall` prints the login and the password of the `root` account of the administration application (backend).
Log in with them once and change the e-mail, the password and the personal data of `root` at once.

## Configuration

KCMS-specific directives of `.env` (the rest are standard Laravel ones):

| Directive | Meaning |
|---|---|
| `APP_ENV` | `local` is the development mode, `production` — production; `testing` enables error displaying if needed |
| `APP_DEBUG` | detailed error stack in the browser; never in production |
| `APP_DEBUG_LEVEL` | error reporting level (integer) in the debug mode; all errors by default |
| `APP_DEBUG_DISPLAY_ERRORS` | `true` forces error displaying regardless of `APP_ENV` |
| `APP_PATH` | name of the subfolder of the host's document root the project is placed in, see below |
| `PUBLIC_ROOT` | name of the public folder if it is not `public`, e.g. `public_html` |
| `DB_ADMIN_USERNAME`, `DB_ADMIN_PASSWORD` | database profile with the rights to create and alter tables (`ecr:sync`) |
| `REDIS_ECR_DB` | number (0–15) of a Redis database used exclusively for the ECR query cache; `null` — off |

KCMS settings are in `config/kcms.php` and `config/kcms/*`; applications of the project are declared in `config/kcms.php` (`app`).

### Public folder with another name

If the document root of the host is not `public`, rename the folder and set it in `.env`:

```dotenv
PUBLIC_ROOT=public_html
```

### Project in a subfolder of the document root

To place the whole project into a subfolder, e.g. `app`:

1. Put the project files into `app/`.
2. Rename `.htaccess.subfolder` to `.htaccess` (it assumes the public folder is `public`; adjust it otherwise).
3. Set in `.env`:

```dotenv
APP_PATH=app
```

## Project structure

```text
app/
  Backend/, Backend.php     administration application (backend)
  Frontend/, Frontend.php   public application (frontend)
  Base/                     code shared by the applications
  Kcms/                     KCMS classes (namespace \Kcms\*) overridden in the project
  Console/, Exceptions/, Http/, Providers/   Laravel layer, already wired to KCMS
config/kcms.php, config/kcms/   KCMS configuration
routes/app/<app>.php        routes of each application (KCMS routing, not Laravel routes)
database/seeders/           KcmsInstall seeder and its initial data
public/                     document root
```

A project adds its own applications (personal accounts, API, etc.) the same way as `backend` and `frontend`:
an entry in `config/kcms.php` (`app`) and a routes file `routes/app/<alias>.php`.

`.gitignore.app` is the `.gitignore` for a project repository: rename it to `.gitignore` when you put the project under Git.

## Updating KCMS

The project is pinned to a release of the KCMS package: `reference` of the `kcms/package` repository entry
in `composer.json` (section `repositories`):

```json
"reference": "v5.5.2026.1124"
```

To update:

1. Find the latest release tag of the package in the corporate repository: tags of the `master` branch,
   format `v5.5.YYYY.MMDD` (sometimes with `.N`).
2. **Read `vendor/kcms/package/UPGRADE.md`** of the new release — it lists required database syncs and behaviour changes.
3. Put the tag into `reference` and run:

```bash
composer update kcms/package
```

4. If `UPGRADE.md` requires it, sync the database structure (`php artisan ecr:sync …`) — on a copy of the database first.

## See also

- `vendor/kcms/package/README.md` — what KCMS is, its modules, versions
- `vendor/kcms/package/UPGRADE.md` — what to do when updating the package
