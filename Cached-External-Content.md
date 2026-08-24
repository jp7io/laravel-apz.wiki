## Cached External Content

Cache the reading, and refresh it on a schedule instead of on a page view.

##### The service

```bash
nano app/Services/WeatherApi.php
```

```php
<?php

namespace App\Services;

use Carbon\CarbonImmutable;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;

/**
 * The reading is cached as a plain array, never as a Weather.
 *
 * Laravel ships `cache.serializable_classes => false`, so any object put in the cache comes back
 * as __PHP_Incomplete_Class. It is silent on the `array` store the test suite uses and a 500 on
 * every page under the database store the app actually runs on.
 */
class WeatherApi
{
    private const string CACHE_KEY = 'weather.current';

    private const string ENDPOINT = 'https://api.openweathermap.org/data/2.5/weather';

    private const int FAILURE_TTL = 600;

    public function current(): ?Weather
    {
        if (! $this->configured()) {
            return null;
        }

        $cached = Cache::get(self::CACHE_KEY);

        if ($cached !== null) {
            // `false` is a cached failure. Without it an outage at OpenWeather is re-dialled on
            // every single page render, since the navbar asks for the reading on all of them.
            return $cached ? Weather::fromArray($cached) : null;
        }

        $weather = $this->fetch();

        $weather === null
            ? Cache::put(self::CACHE_KEY, false, self::FAILURE_TTL)
            : Cache::forever(self::CACHE_KEY, $weather->toArray());

        return $weather;
    }

    /** Force a fetch, keeping the last known reading if the call fails. Runs hourly. */
    public function refresh(): ?Weather
    {
        if (! $this->configured()) {
            return null;
        }

        $weather = $this->fetch();

        if ($weather !== null) {
            Cache::forever(self::CACHE_KEY, $weather->toArray());
        }

        return $weather;
    }

    private function configured(): bool
    {
        return filled(config('services.openweather.key'));
    }

    private function fetch(): ?Weather
    {
        $city = (string) config('services.openweather.city');

        try {
            $response = Http::timeout(5)->get(self::ENDPOINT, [
                'q' => $city,
                'units' => 'metric',
                'appid' => config('services.openweather.key'),
            ]);
        } catch (ConnectionException) {
            return null;
        }

        if (! $response->successful()) {
            return null;
        }

        return new Weather(
            city: $response->json('name') ?: $city,
            temperature: (float) $response->json('main.temp'),
            updatedAt: CarbonImmutable::now(),
        );
    }
}
```

Three things here were each paid for by a bug.

**The reading is cached as an array, never as the `Weather` object.** Laravel ships
`cache.serializable_classes => false`, so no PHP object survives a cache round trip: it comes
back as `__PHP_Incomplete_Class`. The typed return then rejects it and every page 500s. The
default is a defence against deserialization attacks if your `APP_KEY` leaks, and the right
answer is to cache data rather than to widen the allowlist.

That failure hides from the test suite, because `phpunit.xml` selects the `array` cache store,
which holds live references and never serializes anything.
[Tests Setup](https://github.com/jp7io/laravel-apz/wiki/Tests-Setup) says what to do about it.

**A failure is cached too, as `false`.** Cache a null and `Cache::get()` cannot tell it from a
miss, so an outage at OpenWeather is re-dialled on every single render. A sentinel value fixes
that; ten minutes is short enough to recover quickly.

**`configured()` guards both entry points.** Guarding only the read path leaves `refresh()`
calling the API with no key, which means the hourly scheduled command makes a pointless
external request on every install that never set one.

##### The command

```bash
php artisan make:command WeatherUpdate
nano app/Console/Commands/WeatherUpdate.php
```

```php
<?php

namespace App\Console\Commands;

use App\Services\WeatherApi;
use Illuminate\Console\Command;

class WeatherUpdate extends Command
{
    protected $signature = 'weather:update';

    protected $description = 'Fetch the current weather reading and cache it';

    public function handle(WeatherApi $api): int
    {
        $weather = $api->refresh();

        if ($weather === null) {
            $this->error('No reading. Check services.openweather.key and the upstream API.');

            return self::FAILURE;
        }

        $this->info("{$weather->city}: {$weather->temperature} Celsius at {$weather->updatedAt}");

        return self::SUCCESS;
    }
}
```

Commands in `app/Console/Commands` are registered automatically. Laravel 5.2 needed each one
listed in a `$commands` array on the console kernel.

##### Schedule it

```bash
nano routes/console.php
```

```php
<?php

use Illuminate\Support\Facades\Schedule;

Schedule::command('weather:update')->hourly();
```

```bash
php artisan weather:update
php artisan schedule:list
```

##### Read it in the view

`WeatherApi::current()` now answers from the cache, so the component from the previous step
costs nothing per render.

##### Next step: [Tests Setup](https://github.com/jp7io/laravel-apz/wiki/Tests-Setup)
