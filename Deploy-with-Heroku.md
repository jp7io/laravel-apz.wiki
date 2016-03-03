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
export HOST_NAME_HEROKU=`heroku domains | grep herokuapp.com`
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
heroku config:set \
       APP_DEBUG=false \
       APP_ENV=production \
       APP_KEY= \
       APP_LOG=single \
       APP_URL=http://$HOST_NAME_HEROKU \
       CACHE_DRIVER=redis \
       HOST_NAME=$HOST_NAME_HEROKU \
       DB_CONNECTION=pgsql \
       DB_DATABASE= \
       DB_HOST= \
       DB_PASSWORD= \
       DB_USERNAME= \
       MAIL_DRIVER=smtp \
       MAIL_HOST=$MAIL_HOST \
       MAIL_PORT=$MAIL_PORT \
       MAIL_USERNAME=$MAIL_USER \
       MAIL_PASSWORD=$MAIL_PASS \
       MAIL_ADDRESS=youruser@yourmail.com \
       MAIL_NAME="Laravel Apz" \
       QUEUE_DRIVER=redis \
       RECAPTCHA_PUBLIC_KEY=$RECAPTCHA_PUBLIC_KEY \
       RECAPTCHA_PRIVATE_KEY=$RECAPTCHA_PRIVATE_KEY \
       REDIS_HOST= \
       REDIS_PASSWORD= \
       REDIS_PORT= \
       SESSION_DRIVER=file \
       WEATHER_APPID=$WEATHER_APPID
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

##### Next step: [Deploy with Forge](https://github.com/jp7internet/laravel-apz/wiki/Deploy-with-Forge)
