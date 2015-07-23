# Setup

##### Create new Laravel project using composer

```bash
composer create-project laravel/laravel laravel-apz --prefer-dist
```

##### Enter in the app directory

```bash
cd laravel-apz
```

##### Change .gitignore to ignore any .env except .env.example

```bash
nano .gitignore
```

```bash
.env*
!.env.example
```

##### Change default database to sqlite

```bash
nano config/database.php
```

```php
'default' => env('DB_CONNECTION', 'sqlite'),
```

##### Create database

```bash
touch storage/database.sqlite
```

##### Add database to .gitignore

```bash
echo '/storage/*.sqlite' >> .gitignore
```

##### Require PHP 5.5.x and HTML/Forms helpers via composer

```bash
composer require php:~5.5.0
composer require laravelcollective/html
```

##### Add HTML and Forms helpers services providers and facades

```bash
nano config/app.php
```

```php
    'providers' => [
        ...
        Collective\Html\HtmlServiceProvider::class,
    ]
    ...
    'aliases' => [
        ...
        'Form'      => Collective\Html\FormFacade::class,
        'Html'      => Collective\Html\HtmlFacade::class,
    ]
```

##### Override tokensMatch to not use token when request wants JSON

```bash
nano app/Http/Middleware/VerifyCsrfToken.php
```

```php
    protected function tokensMatch($request)
    {
        if ($request->wantsJson()) {
            return true;
        }
        return parent::tokensMatch($request);
    }
```

##### Add options to configure log and url through env

```bash
nano config/app.php
```

```php
    ...
    'url' => env('APP_URL', 'http://localhost'),
    ...
    'log' => env('APP_LOG', 'single'),
    ...
```

##### Start Laravel server

```bash
php artisan serve
```

##### Open app in the browser

```bash
open http://localhost:8000
```

##### Create Git Repo, add all files and commit

```bash
git init
git add .
git commit -m "Basic Laravel app files"
```

##### Next step: [Basic CRUD](https://github.com/jp7internet/laravel-apz/wiki/Basic-CRUD)
