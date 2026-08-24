## Deploy with Docker

The 5.2 version of this guide had three deploy chapters: Heroku, Forge and Elastic Beanstalk.
Heroku's free tier is gone and both live demos are dead. A container image is the one artefact
that runs the same on all of them and on nothing in particular, so this replaces all three.

One image, three roles: the web server, a queue worker and the scheduler. That is the shape the
old Heroku `Procfile` described with its `web:` and `worker:` lines.

##### What to leave out of the image

```bash
nano .dockerignore
```

```gitignore
.env
.env.*
!.env.example
.git
.github
.claude
node_modules
vendor
public/build
public/hot
public/storage
storage/logs/*
storage/framework/cache/data/*
storage/framework/sessions/*
storage/framework/views/*
database/*.sqlite*
tests
*.md
```

`.env` first. Baking a file of secrets into an image is how they end up in a registry.

##### The image

```bash
nano Dockerfile
```

```dockerfile
# syntax=docker/dockerfile:1

FROM node:24-alpine AS assets
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY resources ./resources
COPY vite.config.js ./
COPY app ./app
RUN npm run build

FROM dunglas/frankenphp:php8.5 AS app

RUN install-php-extensions pdo_sqlite pdo_mysql opcache intl zip pcntl

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app

# Dependencies first, so a source edit does not re-resolve them.
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --no-autoloader --prefer-dist --no-interaction

COPY . .
COPY --from=assets /app/public/build ./public/build

RUN composer dump-autoload --no-dev --optimize --classmap-authoritative \
    && php artisan package:discover --ansi \
    && chown -R www-data:www-data storage bootstrap/cache database

COPY docker/entrypoint.sh /usr/local/bin/app-entrypoint
RUN chmod +x /usr/local/bin/app-entrypoint

ENV SERVER_NAME=:80
EXPOSE 80

# FrankenPHP serves /app/public and is its own web server, so there is no fpm and no nginx.
ENTRYPOINT ["app-entrypoint"]
CMD ["--config", "/etc/frankenphp/Caddyfile", "--adapter", "caddyfile"]
```

FrankenPHP rather than php-fpm behind nginx. It is a web server with PHP embedded, so a role is
one process in one container instead of two containers agreeing on a socket. It serves
`/app/public` by default, so there is no server config to write at all.

The build is staged so that a source edit does not redo the slow parts: node builds the assets
in its own stage, and `composer.json`/`composer.lock` are copied before the source so that
editing a controller does not re-resolve dependencies.

`--no-dev` is the point of a production image, and it has a consequence worth knowing: `db:seed`
will not run there, because factories need `fakerphp/faker`, which is a dev dependency.

##### The entrypoint

```bash
nano docker/entrypoint.sh
```

```bash
#!/bin/sh
set -e

# The sqlite file lives on a volume outside /app: a volume mounted over /app/database would
# shadow migrations/, factories/ and seeders/, and migrate would find nothing to run.
if [ "${DB_CONNECTION:-sqlite}" = "sqlite" ]; then
    DB_PATH="${DB_DATABASE:-/data/database.sqlite}"
    mkdir -p "$(dirname "$DB_PATH")"
    [ -f "$DB_PATH" ] || touch "$DB_PATH"
    chown -R www-data:www-data "$(dirname "$DB_PATH")"
fi

# Only the web service migrates. Two containers racing on `migrate` cannot be resolved with
# --isolated here, because its lock lives in the cache table the first migration creates.
if [ "${RUN_MIGRATIONS:-false}" = "true" ]; then
    php artisan migrate --force
fi

php artisan config:cache
php artisan route:cache
php artisan view:cache

exec docker-php-entrypoint "$@"
```

The sqlite file lives on `/data`, outside `/app`. A volume mounted over `/app/database` would
shadow `migrations/`, `factories/` and `seeders/`, and `migrate` would then find nothing to run.

Only the web service migrates. `--isolated` cannot resolve the race between two containers
here, because its lock lives in the cache table that the first migration creates.

The three `:cache` commands are what make a deployed Laravel fast, and they are also why
`env()` must never be called outside `config/`: after `config:cache` it returns nothing.

##### The stack

```bash
nano compose.yaml
```

```yaml
# Production-shaped run of the app: one image, two roles.
#
# Secrets come from the environment, never from a file baked into the image, so APP_KEY has to
# be set before this will start:  APP_KEY=$(php artisan key:generate --show) docker compose up
x-app: &app
  build: .
  image: laravel-apz
  restart: unless-stopped
  environment: &env
    APP_KEY: ${APP_KEY:?set APP_KEY, e.g. APP_KEY=$(php artisan key:generate --show)}
    APP_ENV: production
    APP_DEBUG: "false"
    APP_URL: http://localhost:${APP_PORT:-8012}
    DB_CONNECTION: sqlite
    DB_DATABASE: /data/database.sqlite
    CACHE_STORE: database
    QUEUE_CONNECTION: database
    SESSION_DRIVER: database
    MAIL_MAILER: log
    OPENWEATHER_KEY: ${OPENWEATHER_KEY:-}
    OPENWEATHER_CITY: ${OPENWEATHER_CITY:-Sao Paulo,br}
    RECAPTCHA_SITE_KEY: ${RECAPTCHA_SITE_KEY:-}
    RECAPTCHA_SECRET_KEY: ${RECAPTCHA_SECRET_KEY:-}
  volumes:
    - database:/data

services:
  app:
    <<: *app
    environment:
      <<: *env
      RUN_MIGRATIONS: "true"
    ports:
      - "${APP_PORT:-8012}:80"
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost/up"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 20s

  # The base image ships a HEALTHCHECK against Caddy's admin port. These two run no web server,
  # so they inherit a probe that can never pass and sit there unhealthy for an orchestrator to
  # restart forever. Disabled rather than redefined: a queue worker's liveness is not an HTTP get.
  worker:
    <<: *app
    depends_on:
      app:
        condition: service_healthy
    command: php artisan queue:work --tries=3 --max-time=3600
    healthcheck:
      disable: true

  scheduler:
    <<: *app
    depends_on:
      app:
        condition: service_healthy
    command: php artisan schedule:work
    healthcheck:
      disable: true

volumes:
  database:
```

`APP_KEY` has no default and the `:?` makes compose refuse to start without it. Secrets come
from the environment.

The disabled healthcheck on the worker and the scheduler is not tidying. The FrankenPHP base
image ships a `HEALTHCHECK` against Caddy's admin port; those two containers run no web server,
so they inherit a probe that can never pass and sit permanently unhealthy, which an orchestrator
answers by restarting them forever.

##### Run it

```bash
APP_KEY=$(php artisan key:generate --show) docker compose up -d --build
```

```bash
docker compose ps
curl -fsS http://localhost:8012/up
open http://localhost:8012
```

##### Put something in it

There is no seeder in a production image, so create records the way the application would:

```bash
docker compose exec app php artisan tinker --execute='
  $a = App\Models\Author::create(["name" => "Ada Lovelace", "email" => "ada@example.com"]);
  App\Models\Article::create(["title" => "Notes", "content" => "On the engine.", "author_id" => $a->id]);'
```

##### Check the worker is really working

Recommend an article in the browser, then:

```bash
docker compose logs worker
```

```
worker-1  |  App\Mail\ArticleRecommendation ......... RUNNING
worker-1  |  App\Mail\ArticleRecommendation .... 50.54ms DONE
```

##### Beyond one host

Nothing above is specific to compose. The same image runs on ECS, Kubernetes, Fly or a plain
Docker host; what changes is how the three roles are declared and where `APP_KEY` comes from.
For anything with more than one web container, move off sqlite: point `DB_CONNECTION` at
Postgres or MySQL, and `CACHE_STORE`, `QUEUE_CONNECTION` and `SESSION_DRIVER` at that database
or at Redis. A file on a volume is not shared state.

##### Next step: [Update README](https://github.com/jp7io/laravel-apz/wiki/Update-README)
