## Jobs Queue

Sending mail during a request makes the user wait on an SMTP conversation. Queue it instead and
the request returns immediately.

##### It is already queued

`ArticleRecommendation implements ShouldQueue`, and the controller calls `queue()`:

```php
Mail::to($request->string('email')->value())->queue(new ArticleRecommendation($article));
```

That is the whole change. Laravel 5.2 needed a `Job` class in `app/Jobs`, `DispatchesJobs` on
the controller, and `Mail::queue()` with a closure. None of that exists now.

##### Pick a driver

```bash
nano .env
```

```
QUEUE_CONNECTION=database
```

The `jobs` and `failed_jobs` tables ship in the default migrations, so `database` needs no
setup at all. Redis is one line away if you want it:

```
QUEUE_CONNECTION=redis
REDIS_CLIENT=predis
```

`REDIS_CLIENT` matters. Laravel defaults it to `phpredis`, which is a C extension; `predis` is
the pure-PHP client this project depends on. Leaving the default while only predis is installed
fails with `Class "Redis" not found`.

##### Run a worker

```bash
php artisan queue:work
```

##### Watch it

Submit a recommendation, and the worker prints the job:

```
2026-08-24 21:37:01 App\Mail\ArticleRecommendation ......... RUNNING
2026-08-24 21:37:01 App\Mail\ArticleRecommendation .... 50.54ms DONE
```

##### A worker holds the code it booted with

`queue:work` loads the application once and reuses it, so a deployment has to restart the
workers or they keep running the old code:

```bash
php artisan queue:restart
```

`queue:listen` reboots per job and needs no restart, at the cost of being much slower. Use
`queue:work` and remember the restart.

##### The scheduler

The other background runner. Scheduled commands are declared in `routes/console.php` in
Laravel 11 and later, not in a console kernel:

```bash
nano routes/console.php
```

```php
<?php

use Illuminate\Support\Facades\Schedule;

Schedule::command('weather:update')->hourly();
```

The command it runs arrives in
[Cached External Content](https://github.com/jp7io/laravel-apz/wiki/Cached-External-Content).

```bash
php artisan schedule:list
php artisan schedule:work
```

In production it is one cron entry calling `schedule:run` every minute, or a container running
`schedule:work`. See [Deploy with Docker](https://github.com/jp7io/laravel-apz/wiki/Deploy-with-Docker).

##### Next step: [Captcha](https://github.com/jp7io/laravel-apz/wiki/Captcha)
