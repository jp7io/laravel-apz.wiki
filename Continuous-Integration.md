## Continuous Integration

The 5.2 version used Codeship, with a `codeship-steps.yml`, a Selenium server to boot and
Code Climate for coverage. GitHub Actions runs in the repository the code already lives in.

##### The workflow

```bash
mkdir -p .github/workflows
nano .github/workflows/ci.yml
```

```yaml
name: CI

on:
  push:
    branches: [master]
  pull_request:

jobs:
  php:
    name: PHP ${{ matrix.php }}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        php: ['8.4', '8.5']
    steps:
      - uses: actions/checkout@v5

      - uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}
          coverage: none

      - run: composer install --prefer-dist --no-interaction --no-progress
      - run: cp .env.example .env && php artisan key:generate

      - run: vendor/bin/pint --test
      - run: composer analyse
      - run: php artisan test

  browser:
    name: Browser
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          coverage: none

      - uses: actions/setup-node@v6
        with:
          node-version: 24
          cache: npm

      - run: composer install --prefer-dist --no-interaction --no-progress
      - run: cp .env.example .env && php artisan key:generate
      - run: touch database/database.sqlite && php artisan migrate --force

      - run: npm ci
      - run: npm run build
      - run: npx playwright install --with-deps chromium

      # run-all boots `php artisan serve` itself.
      - run: npm run e2e:all
```

Two jobs, because they need different things. The PHP job runs the gates on a matrix of
versions and needs nothing but PHP. The browser job needs node, a built bundle and Chromium,
and boots the app itself.

No service containers: the app runs on sqlite, so there is no database to stand up, and
`run-all.mjs` starts `php artisan serve`.

##### Push it and watch

```bash
git add .github
git commit -m "Add CI"
git push
gh run watch
```

##### What CI catches that your machine does not

The first run of this workflow failed, and the reason is worth repeating. `composer.json`
declared `php: ^8.3`, copied from the Laravel skeleton, so it looked right. But the lockfile
had been resolved on PHP 8.5, which pinned Symfony 8.1, and Symfony 8.1 requires PHP 8.4.1.
The shipped lockfile could not install on the version the manifest advertised.

Nothing local could see it, because the only PHP on that machine was 8.5. A version matrix is
the cheapest way to find out that your lockfile and your manifest disagree.

The fix was to declare the floor that actually installs:

```json
    "require": {
        "php": "^8.4.1",
```

Pinning `config.platform.php` to 8.3 instead would have held Symfony at 7.4 for everyone, in
order to support a version the project does not run.

##### Next step: [Deploy with Docker](https://github.com/jp7io/laravel-apz/wiki/Deploy-with-Docker)
