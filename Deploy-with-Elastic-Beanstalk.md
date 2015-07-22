## Deploy with Elastic Beanstalk

##### Requirements

```bash
brew install aws-elasticbeanstalk
```

##### Init

```bash
eb init laravel-apz --platform php5.5
```

##### Download Papertrail config

```bash
mkdir .ebextensions
```

```bash
wget https://gist.githubusercontent.com/leonsodhi/8eb28e06b2c35c136bf8/raw/6e6832c1328e04e4530e51cc6cf2d09b79d0563c/01papertrail.config -O .ebextensions/01-papertrail.config
```

##### Set Papertrail version, files, hostname, host and port

```bash
nano .ebextensions/01-papertrail.config
```

```yml
sources:
  /home/ec2-user: https://github.com/papertrail/remote_syslog2/releases/download/v0.14/remote_syslog_linux_amd64.tar.gz

files:
  "/etc/log_files.yml":
    mode: "00644"
    owner: root
    group: root
    encoding: plain
    content: |
      files:
        - /var/log/aws-sqsd/default.log
        - /var/log/eb-activity.log
        - /var/log/eb-commandprocessor.log
        - /var/log/eb-version-deployment.log
        - /var/log/httpd/error_log
        - /var/log/messages
      hostname: laravel-apz
      destination:
        host: <YOUR-LOG-DESTINATION>
        port: <YOUR-PORT-NUMBER>
        protocol: tls
...
```

##### Basic config

```bash
nano .ebextensions/02-option-settings.config
```

```yml
option_settings:
  - namespace: aws:elasticbeanstalk:container:php:phpini
    option_name: document_root
    value: '/public'
  - namespace: aws:elasticbeanstalk:container:php:phpini
    option_name: composer_options
    value: '--no-dev'
```

##### Pre build scripts

```bash
nano .ebextensions/03-install-nodejs.config
```

```yml
commands:
  01getNodeRepo:
    command: "curl --silent --location https://rpm.nodesource.com/setup | bash -"
  02installNode:
    command: "yum install -y nodejs"
  03updateNpm:
    command: "npm install npm -g"
  04enableSudo:
    command: "echo Defaults:root \\!requiretty >> /etc/sudoers"
```

##### Post build scripts

```bash
nano .ebextensions/04-deploy-script.config
```

```yml
container_commands:
  01artisanMigrate:
    command: "php artisan migrate --force"
  02npmInstall:
    command: "sudo npm install"
  03bowerInstall:
    command: "sudo ./node_modules/.bin/bower install --allow-root"
  04gulp:
    command: "sudo ./node_modules/.bin/gulp --production"
```

##### Add Elastic Beanstalk config to Git

```bash
git add .
git commit -m "Add config to deploy with Elastic Beanstalk"
```

##### Create instance

```bash
eb create laravel-apz-dev \
   --instance_type t1.micro \
   --single \
   --instance_profile aws-elasticbeanstalk-ec2-role \
   --database \
   --database.username laravelapz \
   --database.password DB_PASSWORD \
   --keyname KEYNAME
```

##### Set environment variables

```bash
source .env
```

```bash
eb setenv \
APP_DEBUG=false \
APP_ENV=production \
APP_KEY=$APP_KEY \
APP_LOG=syslog \
APP_URL=http://laravel-apz.domain \
CACHE_DRIVER=file \
HOST_NAME=laravel-apz.domain \
DB_CONNECTION=mysql \
DB_DATABASE=ebdb \
DB_HOST=$DB_HOST \
DB_PASSWORD=$DB_PASSWORD \
DB_USERNAME=laravelapz \
MAIL_DRIVER=smtp \
MAIL_HOST=$MAIL_HOST \
MAIL_PORT=$MAIL_PORT \
MAIL_USERNAME=$MAIL_USERNAME \
MAIL_PASSWORD=$MAIL_PASSWORD \
MAIL_ADDRESS=equipe@jp7.com.br \
MAIL_NAME="Laravel Apz" \
QUEUE_DRIVER=sqs \
RECAPTCHA_PUBLIC_KEY=$RECAPTCHA_PUBLIC_KEY \
RECAPTCHA_PRIVATE_KEY=$RECAPTCHA_PRIVATE_KEY \
REDIS_HOST=AWS_REDIS_HOST \
SESSION_DRIVER=file
```

##### Deploy

```bash
eb deploy
```

##### Open

```bash
eb open
```

##### Add AWS SDK

```bash
composer require aws/aws-sdk-php-laravel
```

##### Change queue config to allow env variables

```bash
nano config/queue.php
```

```php
...
'sqs' => [
    'driver' => 'sqs',
    'key'    => env('SQS_PUBLIC_KEY', 'your-public-key'),
    'secret' => env('SQS_SECRET_KEY', 'your-secret-key'),
    'queue'  => env('SQS_URL', 'your-queue-url'),
    'region' => env('SQS_REGION', 'us-east-1'),
],
...
```

##### Create a route for queue

```bash
nano app/Http/routes.php
```

```php
...
Route::post('queue/receive', function () {
    return Queue::marshal();
});
```

##### Add queue url config

```bash
nano .ebextensions/02-option-settings.config
```

```yml
option_settings:
  ...
  - namespace: aws:elasticbeanstalk:sqsd
    option_name: HttpPath
    value: '/queue/receive'
```

##### Add Simple Queue Service config to Git

```bash
git add .
git commit -m "Add config to use Simple Queue Service"
```

##### Create worker instance

```bash
eb create laravel-apz-worker-dev \
   --instance_type t1.micro \
   --single \
   --tier worker \
   --instance_profile aws-elasticbeanstalk-ec2-worker-role \
   --keyname KEYNAME
```

```bash
eb use laravel-apz-worker-dev
```

##### Add AWS/SQS credentials to .env

```bash
nano .env
```

```bash
...
QUEUE_DRIVER=sqs
...
SQS_PUBLIC_KEY=
SQS_SECRET_KEY=
SQS_URL=
SQS_REGION=
```

##### Set environment variables

```bash
source .env
```

```bash
eb setenv \
APP_DEBUG=false \
APP_ENV=production \
APP_KEY=$APP_KEY \
APP_LOG=syslog \
APP_URL=http://laravel-apz.domain \
CACHE_DRIVER=file \
HOST_NAME=laravel-apz.domain \
DB_CONNECTION=mysql \
DB_DATABASE=ebdb \
DB_HOST=$DB_HOST \
DB_PASSWORD=$DB_PASSWORD \
DB_USERNAME=laravelapz \
MAIL_DRIVER=smtp \
MAIL_HOST=$MAIL_HOST \
MAIL_PORT=$MAIL_PORT \
MAIL_USERNAME=$MAIL_USERNAME \
MAIL_PASSWORD=$MAIL_PASSWORD \
MAIL_ADDRESS=equipe@jp7.com.br \
MAIL_NAME="Laravel Apz" \
QUEUE_DRIVER=sqs \
RECAPTCHA_PUBLIC_KEY=$RECAPTCHA_PUBLIC_KEY \
RECAPTCHA_PRIVATE_KEY=$RECAPTCHA_PRIVATE_KEY \
REDIS_HOST=AWS_REDIS_HOST \
SESSION_DRIVER=file \
SQS_PUBLIC_KEY=$SQS_PUBLIC_KEY \
SQS_SECRET_KEY=$SQS_SECRET_KEY \
SQS_URL=$SQS_URL \
SQS_REGION=$SQS_REGION
```

##### Deploy

```bash
eb deploy
```