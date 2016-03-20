# How to Run the App

## Prerequisites

##### Homebrew packages

```bash
brew install node
brew install redis
```

##### Install Bower and Gulp globally

```bash
npm install -g bower
npm install -g gulp
```

##### Install app packages

```bash
npm install
bower install
composer install
```

##### Set environment variables

```bash
nano .env
```

```bash
APP_ENV=local
APP_DEBUG=true
APP_KEY=SomeRandomString

DB_CONNECTION=sqlite

CACHE_DRIVER=redis
SESSION_DRIVER=file
QUEUE_DRIVER=redis

MAIL_DRIVER=smtp
MAIL_HOST=mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null

MAIL_ADDRESS=youruser@yourmail.com
MAIL_NAME="Laravel Apz"

RECAPTCHA_PUBLIC_KEY=YourCaptchaPublicKey
RECAPTCHA_PRIVATE_KEY=YourCaptchaPrivateKey

WEATHER_APPID=YOUR_WEATHER_APPID
```

##### Generate app key

```bash
php artisan key:generate
```

##### Compile assets

```bash
gulp
```

##### Create and migrate database

```bash
touch database/database.sqlite
php artisan migrate
```

##### Run

```bash
php artisan serve
```

```bash
redis-server
```

```bash
php artisan queue:listen
```

```bash
php artisan schedule:run
```

##### Open in the browser

```bash
open http://localhost:8000
```

# Testing

##### Prerequisites

```bash
brew install selenium-server-standalone
brew install php70-xdebug
```

##### Set environment variables for testing

```bash
cp .env .env.testing
nano .env.testing
```

```bash
APP_ENV=testing
...
SQLITE_FILE=testing.sqlite
...
```

##### Create and migrate database

```bash
touch database/testing.sqlite
php artisan migrate --env=testing
```

##### Run servers, queues listeners and schedules

```bash
php artisan serve --env=testing
```

```bash
redis-server
```

```bash
php artisan queue:listen
```

##### Run Selenium and tests

```bash
selenium-server
```

```bash
vendor/bin/codecept run
```
