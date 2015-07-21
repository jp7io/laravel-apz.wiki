## Deploy with Elastic Beanstalk

##### Requirements

```bash
brew install aws-elasticbeanstalk
```

##### Init

```bash
eb init laravel-apz --platform php5.5
```

##### Config

```bash
nano .elasticbeanstalk/laravel-apz.cfg.yml
```

```yml
EnvironmentConfigurationMetadata:
  Description: Basic configuration to run Laravel Apz.
  DateModified: '1437419238000'
  DateCreated: '1437419238000'
AWSConfigurationTemplateVersion: 1.1.0.0
EnvironmentTier:
  Name: WebServer
  Type: Standard
SolutionStack: 64bit Amazon Linux 2015.03 v1.4.3 running PHP 5.5
OptionSettings:
  aws:elb:loadbalancer:
    CrossZone: true
  aws:elasticbeanstalk:command:
    BatchSize: '30'
    BatchSizeType: Percentage
  aws:autoscaling:launchconfiguration:
    IamInstanceProfile: aws-elasticbeanstalk-ec2-role
  aws:elb:policies:
    ConnectionDrainingEnabled: true
  aws:autoscaling:updatepolicy:rollingupdate:
    RollingUpdateType: Health
    RollingUpdateEnabled: true
  aws:elb:healthcheck:
    Interval: '30'
  aws:elasticbeanstalk:container:php:phpini:
    document_root: '/public'
    composer_options: '--no-dev'
```

##### Create instance using config

```bash
eb create \
   --cfg=laravel-apz \
   --instance_type t1.micro \
   --single \
   --database \
   --database.username laravel_apz \
   --database.password DATABASE_PASSWORD
```

##### Pre build scripts

```bash
mkdir .ebextensions
```

```bash
nano .ebextensions/00-install-nodejs.config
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
nano .ebextensions/01-artisan-migrate.config
```

```yml
container_commands:
   01artisanMigrate:
      command: "php artisan migrate --force"
```

```bash
nano .ebextensions/02-install-nodejs.config
```

```yml
container_commands:
  01npmInstall:
    command: "sudo npm install"
  02bowerInstall:
    command: "sudo ./node_modules/.bin/bower install --allow-root"
  03gulp:
    command: "sudo ./node_modules/.bin/gulp --production"
```

##### Add Elastic Beanstalk config to Git

```bash
git add .
git commit -m "Add config to deploy with Elastic Beanstalk"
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
DB_DATABASE=RDS_DB_NAME \
DB_HOST=RDS_DB_HOST \
DB_PASSWORD=RDS_DB_PASSWORD \
DB_USERNAME=RDS_DB_USERNAME \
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