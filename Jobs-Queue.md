## Jobs Queue

##### Change mailer send to queue usage

```bash
nano app/Mailers/ArticleMailer.php
```

```php
...
Mail::queue('emails.article', ['article' => $article], function ($message) use ($email) {
...
```

##### Install Redis server

```bash
brew install redis
```

##### Add Redis to Laravel

```bash
composer require predis/predis
```

##### Set Redis as queue driver

```bash
nano .env
```

```bash
...
QUEUE_DRIVER=redis
```

##### Change default database for failed jobs to sqlite

```bash
nano config/queue.php
```

```php
...
'failed' => [
        'database' => 'sqlite', 'table' => 'failed_jobs',
    ],
...
```

##### Create failed jobs table

```bash
php artisan queue:table
php artisan queue:failed-table
php artisan migrate
```

##### Run the server

```bash
php artisan serve
```

##### Run the Redis server

```bash
redis-server
```

##### Run queue listen

```bash
php artisan queue:listen
```

##### Before running verify if you have this article

```bash
open http://localhost:8000/articles/1/recommendations/create
```

##### Check your e-mail or if you configure to pretend send mail you can check the log

```bash
tail storage/logs/laravel.log
```

##### Add dump.rdb to .gitignore

```bash
echo 'dump.rdb' >> .gitignore
```

##### Add queue with Redis to Git

```bash
git add .
git commit -m "Use queue with Redis to send e-mails"
```

##### Next step: [Captcha](https://github.com/jp7internet/laravel-apz/wiki/Captcha)
