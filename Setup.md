## Setup

##### Create a new Laravel project

```bash
composer create-project laravel/laravel laravel-apz
cd laravel-apz
```

Laravel 13 needs PHP 8.4.1 or newer. The installer already gives you Vite, Tailwind and a
sqlite database, so most of what the 5.2 version of this guide installed by hand is now the
default.

##### Look at what you were given

```bash
ls
```

The pieces this guide will touch:

| Path | What it is |
|---|---|
| `bootstrap/app.php` | routing, middleware and exception handling, all in one place |
| `routes/web.php` | every URL the app answers |
| `app/Models` | Eloquent models |
| `database/migrations` | schema, as anonymous classes |
| `resources/views` | Blade templates and components |
| `resources/css`, `resources/js` | the front end Vite builds |

There is no `app/Http/Kernel.php` and no `app/Console/Kernel.php`. Middleware and scheduled
commands are configured in `bootstrap/app.php` and `routes/console.php`.

##### Confirm the database

`.env` already points at sqlite, and `composer create-project` created and migrated the file:

```bash
php artisan migrate:status
```

##### Pin the port

The framework default is 8000, which is a busy port on a machine running more than one
project. Pick one and make it the default:

```bash
echo 'SERVER_PORT=8011' >> .env
```

`artisan serve` reads `SERVER_PORT` as its option default, which also means it now fails
outright when the port is taken instead of quietly moving to the next one.

##### Start the app

```bash
php artisan serve
open http://localhost:8011
```

##### Commit

```bash
git init
git add .
git commit -m "Basic Laravel app files"
```

##### Next step: [Basic CRUD](https://github.com/jp7io/laravel-apz/wiki/Basic-CRUD)
