## Asynchronous External Content

The navbar shows the current temperature in Sao Paulo, from the OpenWeather API.

The 5.2 version fetched it in the browser with `$.getJSON`, which put the API key in the page
source where anyone could read it. Do it on the server instead. This step builds the naive
version; [Cached External Content](https://github.com/jp7io/laravel-apz/wiki/Cached-External-Content)
fixes what is wrong with it.

##### Get a key

Sign up at https://openweathermap.org/api and put it in `.env`:

```
OPENWEATHER_KEY=
OPENWEATHER_CITY="Sao Paulo,br"
```

```bash
nano config/services.php
```

```php
    'openweather' => [
        'key' => env('OPENWEATHER_KEY'),
        'city' => env('OPENWEATHER_CITY', 'Sao Paulo,br'),
    ],
```

Never read `env()` outside `config/`. `php artisan config:cache`, which any production deploy
runs, stops `env()` returning anything at all.

##### A value object for the reading

```bash
mkdir -p app/Services
nano app/Services/Weather.php
```

```php
<?php

namespace App\Services;

use Carbon\CarbonImmutable;

final readonly class Weather
{
    public function __construct(
        public string $city,
        public float $temperature,
        public CarbonImmutable $updatedAt,
    ) {}

    /** @param array{city: string, temperature: float, updated_at: string} $cached */
    public static function fromArray(array $cached): self
    {
        return new self(
            city: $cached['city'],
            temperature: $cached['temperature'],
            updatedAt: CarbonImmutable::parse($cached['updated_at']),
        );
    }

    /** @return array{city: string, temperature: float, updated_at: string} */
    public function toArray(): array
    {
        return [
            'city' => $this->city,
            'temperature' => $this->temperature,
            'updated_at' => $this->updatedAt->format('Y-m-d\\TH:i:s.uP'),
        ];
    }
}
```

##### Fetch it

The first, naive version:

```php
    public function current(): ?Weather
    {
        $response = Http::timeout(5)->get(self::ENDPOINT, [
            'q' => config('services.openweather.city'),
            'units' => 'metric',
            'appid' => config('services.openweather.key'),
        ]);

        return new Weather(
            city: $response->json('name'),
            temperature: (float) $response->json('main.temp'),
            updatedAt: CarbonImmutable::now(),
        );
    }
```

`Http` is Laravel's HTTP client, a wrapper around Guzzle. It replaces `file_get_contents`,
which the 5.2 version used and which returns `false` on failure, so a bad response became
`json_decode(false)` and then a fatal on the next property read.

##### Show it

```bash
nano resources/views/components/weather.blade.php
```

```blade
@php($weather = app(App\Services\WeatherApi::class)->current())

@if ($weather)
    <p {{ $attributes->merge(['class' => 'text-sm text-slate-500']) }}>
        {{ $weather->city }}: {{ $weather->temperature }} Celsius.
        Last update {{ $weather->updatedAt->diffForHumans() }}
    </p>
@endif
```

```bash
nano resources/views/components/nav.blade.php
```

```blade
        <x-weather class="ms-auto" />
```

##### What is wrong with this

Every page render calls OpenWeather. The navbar is on every page, so browsing the app hammers
a third-party API, every request waits on it, and the free tier's rate limit arrives quickly.
That is the next step.

##### Next step: [Cached External Content](https://github.com/jp7io/laravel-apz/wiki/Cached-External-Content)
