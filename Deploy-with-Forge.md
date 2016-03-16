## Deploy with Forge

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

##### Create Forge server

```bash
open https://forge.laravel.com/servers
```

![Create Forge server](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-server-create.png)

##### Wait for this e-mail message

```
Your Laravel Forge server has been provisioned!

...

Server Details:

Name: YOUR_SERVER_NAME
IP Address: YOUR_SERVER_IP
Username: forge
Sudo Password: YOUR_SUDO_PASSWORD
Database Username: forge
Database Password: YOUR_DB_PASSWORD
```

##### Create site

![Create site](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-site-create.png)

##### Link to GitHub repository

![Link to GitHub repository](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-site-install-repository.png)

##### Set .env variables

![Set .env variables](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-site-env.png)

```bash
APP_DEBUG=false
APP_ENV=production
APP_KEY=YOUR_APP_KEY
APP_LOG=syslog
APP_URL=http://laravel-apz.domain
CACHE_DRIVER=redis
HOST_NAME=laravel-apz.domain
DB_CONNECTION=mysql
DB_DATABASE=forge
DB_HOST=localhost
DB_PASSWORD=YOUR_DB_PASSWORD
DB_USERNAME=forge
MAIL_DRIVER=smtp
MAIL_HOST=YOUR_MAIL_HOST
MAIL_PORT=YOUR_MAIL_PORT
MAIL_USERNAME=YOUR_MAIL_USERNAME
MAIL_PASSWORD=YOUR_MAIL_PASSWORD
MAIL_ADDRESS=user@laravel-apz.domain
MAIL_NAME="Laravel Apz"
QUEUE_DRIVER=redis
RECAPTCHA_PUBLIC_KEY=YOUR_RECAPTCHA_PUBLIC_KEY
RECAPTCHA_PRIVATE_KEY=YOUR_RECAPTCHA_PUBLIC_KEY
REDIS_HOST=localhost
SESSION_DRIVER=file
WEATHER_APPID=YOUR_WEATHER_APPID
```

##### Change deploy script

![Change deploy script](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-site-deploy-script.png)

```bash
cd /home/forge/default
git pull origin master
npm install
composer install --no-interaction --no-dev --prefer-dist
composer compile --no-interaction --no-dev
php artisan migrate --force
```

##### Add worker with Redis to process queues

![Add worker with Redis to process queues](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-site-worker.png)

##### Add scheduler to run commands on every hour

![Add scheduler to run commands on every hour](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-server-schedule.png)

##### Get Papertrail host

```bash
open https://papertrailapp.com/systems/setup
```

![Get Papertrail host](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/papertrail-host.png)

##### Add Papertrail to Forge server

![Add Papertrail to Forge server](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/forge-server-papertrail.png)

##### Next step: [Update README](https://github.com/jp7internet/laravel-apz/wiki/Update-README)
