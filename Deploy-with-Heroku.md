## Deploy with Heroku

##### Add bower install and gulp --production to composer.json

```bash
nano composer.json
```

```js
...
    "scripts": {
        ...
        "compile": [
            "./node_modules/.bin/bower install",
            "./node_modules/.bin/gulp --production"
        ]
    },
    ...
```

```bash
composer update
```

##### Add options to configure Redis through env

```bash
nano config/database.php
```

```php
    ...
    'redis' => [

        'cluster' => false,

        'default' => [
            'host'      => env('REDIS_HOST', '127.0.0.1'),
            'port'      => env('REDIS_PORT', '6379'),
            'password'  => env('REDIS_PASSWORD', ''),
            'database'  => 0,
        ],

    ],
    ...
```

##### Add procfile

```bash
nano Procfile
```

```bash
web: vendor/bin/heroku-php-apache2 public/
worker: php artisan queue:listen
```

##### Add deploy with Heroku to Git

```bash
git add .
git commit -m "Add deploy with Heroku"
```

##### Create Heroku App

```bash
heroku create
```

##### Set buildpacks (Node must be the first)

```bash
heroku buildpacks:set https://github.com/heroku/heroku-buildpack-php
heroku buildpacks:add --index 1 https://github.com/heroku/heroku-buildpack-nodejs
```

##### Get host name

```bash
export HOST_NAME_HEROKU=`heroku info -s | grep domain_name | cut -d= -f2`
```

##### Add host name to Recaptcha domains

```bash
open https://www.google.com/recaptcha/admin#list
```

##### Create database and Redis

```bash
heroku addons:create heroku-postgresql:hobby-dev
heroku addons:create heroku-redis:hobby-dev
```

##### Get Postgres and Redis connection info

```bash
heroku config:get DATABASE_URL
```

```bash
heroku config:get REDIS_URL
```

##### Set ENV variables to Heroku

```bash
heroku config:set APP_DEBUG=false
heroku config:set APP_ENV=production
heroku config:set APP_KEY=
heroku config:set APP_LOG=single
heroku config:set APP_URL=http://$HOST_NAME_HEROKU
heroku config:set CACHE_DRIVER=redis
heroku config:set HOST_NAME=$HOST_NAME_HEROKU
heroku config:set DB_CONNECTION=pgsql
heroku config:set DB_DATABASE=
heroku config:set DB_HOST=
heroku config:set DB_PASSWORD=
heroku config:set DB_USERNAME=
heroku config:set MAIL_DRIVER=smtp
heroku config:set MAIL_HOST=$MAIL_HOST
heroku config:set MAIL_PORT=$MAIL_PORT
heroku config:set MAIL_USERNAME=$MAIL_USER
heroku config:set MAIL_PASSWORD=$MAIL_PASS
heroku config:set MAIL_ADDRESS=youruser@yourmail.com
heroku config:set MAIL_NAME="Laravel Apz"
heroku config:set QUEUE_DRIVER=redis
heroku config:set RECAPTCHA_PUBLIC_KEY=$RECAPTCHA_PUBLIC_KEY
heroku config:set RECAPTCHA_PRIVATE_KEY=$RECAPTCHA_PRIVATE_KEY
heroku config:set REDIS_HOST=
heroku config:set REDIS_PASSWORD=
heroku config:set REDIS_PORT=
heroku config:set SESSION_DRIVER=file
```

##### Push to Heroku and migrate

```bash
git push heroku master
heroku run php artisan migrate
```

##### Start worker dyno

```bash
heroku ps:scale worker=1
```

##### Add scheduler to run commands on every hour

```bash
heroku addons:create scheduler:standard
heroku addons:open scheduler
```

```bash
php artisan schedule:run
```

![Set scheduler on Heroku](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/heroku-scheduler.png)

##### Open the app

```bash
heroku open
```

##### Add Papertrail

```bash
heroku addons:create papertrail
heroku addons:open papertrail
```