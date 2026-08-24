## Getting Started

The short version, for running the finished app rather than building it.

##### Requirements

PHP 8.4.1 or newer, Composer, Node 22 or newer. Docker only if you want the container stack.

##### Clone and set up

```bash
git clone https://github.com/jp7io/laravel-apz.git
cd laravel-apz
composer setup
```

`composer setup` installs both dependency sets, copies `.env`, generates the application key,
creates and migrates the sqlite database and builds the front end.

##### Run it

```bash
composer dev
```

That runs the web server, Vite, a queue worker and a log tail together. The app answers on
http://localhost:8011.

Or just the server, using the assets already built:

```bash
php artisan serve
```

##### Put some data in it

```bash
php artisan db:seed
```

##### Optional keys

Neither is required. Without them the feature stays out of the way rather than failing.

| Key | Turns on |
|---|---|
| `OPENWEATHER_KEY` | the temperature in the navbar |
| `RECAPTCHA_SITE_KEY` and `RECAPTCHA_SECRET_KEY` | reCAPTCHA v2 on every form |

##### Tests

```bash
composer test
composer analyse
composer format

npx playwright install chromium
npm run e2e:all
```

The browser suite truncates the database before each script. Re-seed afterwards with
`php artisan db:seed`.

##### Containers

```bash
APP_KEY=$(php artisan key:generate --show) docker compose up -d --build
open http://localhost:8012
```

See [Deploy with Docker](https://github.com/jp7io/laravel-apz/wiki/Deploy-with-Docker).

##### Ports

| Port | What |
|---|---|
| 8011 | `artisan serve`, pinned via `SERVER_PORT` |
| 5177 | Vite dev server, `strictPort` |
| 8012 | the compose stack |

All three are pinned and refuse to move rather than sliding onto a neighbouring project, which
on a machine running several apps is the difference between a startup error and quietly serving
someone else's application.
