## Deploy with Elastic Beanstalk

##### Requirements

```bash
brew install aws-elasticbeanstalk
```

##### Init

```bash
eb init laravel-apz --platform php5.5
```

##### Basic config

```bash
mkdir .ebextensions
```

```bash
nano .ebextensions/00-option-settings.config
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
nano .ebextensions/01-install-nodejs.config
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
nano .ebextensions/02-deploy-script.config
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

##### Create instance using config

```bash
eb create laravel-apz-dev \
   --instance_type t1.micro \
   --single \
   --database \
   --database.username laravelapz \
   --database.password DATABASE_PASSWORD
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
CACHE_DRIVER=redis \
HOST_NAME=laravel-apz.domain \
DB_CONNECTION=mysql \
DB_DATABASE=ebdb \
DB_HOST=RDS_DB_HOST \
DB_PASSWORD=RDS_DB_PASSWORD \
DB_USERNAME=laravelapz \
MAIL_DRIVER=smtp \
MAIL_HOST=YOUR_MAIL_HOST \
MAIL_PORT=YOUR_MAIL_PORT \
MAIL_USERNAME=YOUR_MAIL_USERNAME \
MAIL_PASSWORD=YOUR_MAIL_PASSWORD \
MAIL_ADDRESS=equipe@jp7.com.br \
MAIL_NAME="Laravel Apz" \
QUEUE_DRIVER=redis \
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