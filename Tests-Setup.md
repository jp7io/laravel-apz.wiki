## Tests Setup

The 5.2 version ran Codeception with three suites, a Selenium server and a `codeception.yml`.
Laravel ships PHPUnit configured, so this step is mostly about knowing where the traps are.

##### What is already there

```bash
cat phpunit.xml
```

Two suites, `tests/Unit` and `tests/Feature`, and an in-memory sqlite database:

```xml
        <env name="DB_CONNECTION" value="sqlite"/>
        <env name="DB_DATABASE" value=":memory:"/>
```

##### The split this project uses

`tests/Unit` is what needs no database: the weather cache and the reCAPTCHA rule, both driven
through `Http::fake()`. `tests/Feature` is the HTTP surface. Both boot the application, which
is why they extend `Tests\TestCase` rather than PHPUnit's own base class.

##### Make the suite independent of the front end build

```bash
nano tests/TestCase.php
```

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    /** The bundle is the browser suite's business; this one must run without a node build. */
    protected function setUp(): void
    {
        parent::setUp();

        $this->withoutVite();
    }
}
```

Without `withoutVite()`, every test that renders a page fails with `Vite manifest not found`
until someone runs `npm run build`. The real bundle is the browser suite's job.

##### The trap worth knowing before you write a cache test

`phpunit.xml` sets `CACHE_STORE=array`. The array store keeps live object references and never
serializes, so it cannot see a value that the real store would refuse to unserialize. That gap
hid a 500 on every page of this app.

Any test that cares about the cache round trip has to say so:

```bash
nano tests/Feature/WeatherCacheTest.php
```

```php
<?php

namespace Tests\Feature;

use App\Services\Weather;
use App\Services\WeatherApi;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

/**
 * The cache round-trip on a store that actually serializes.
 *
 * phpunit.xml runs on the `array` store, which holds live references and therefore cannot see a
 * value the framework refuses to unserialize. That gap hid a 500 on every page.
 */
class WeatherCacheTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();

        config([
            'cache.default' => 'database',
            'services.openweather.key' => 'test-key',
            'services.openweather.city' => 'Sao Paulo,br',
        ]);

        Http::fake(['api.openweathermap.org/*' => Http::response(['name' => 'Sao Paulo', 'main' => ['temp' => 18]])]);
    }

    public function test_the_reading_survives_a_serializing_store(): void
    {
        $api = app(WeatherApi::class);
        $api->refresh();

        $weather = $api->current();

        $this->assertInstanceOf(Weather::class, $weather);
        $this->assertSame('Sao Paulo', $weather->city);
        $this->assertSame(18.0, $weather->temperature);
    }

    public function test_the_navbar_shows_the_reading(): void
    {
        $this->get('/')
            ->assertOk()
            ->assertSee('Sao Paulo: 18 Celsius');
    }

    public function test_the_navbar_stays_quiet_without_a_key(): void
    {
        config(['services.openweather.key' => null]);

        $this->get('/')
            ->assertOk()
            ->assertDontSee('Celsius');
    }
}
```

##### Factories

```bash
nano database/factories/AuthorFactory.php
```

```php
<?php

namespace Database\Factories;

use App\Models\Author;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<Author> */
class AuthorFactory extends Factory
{
    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->safeEmail(),
        ];
    }
}
```

```bash
nano database/factories/ArticleFactory.php
```

```php
<?php

namespace Database\Factories;

use App\Models\Article;
use App\Models\Author;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<Article> */
class ArticleFactory extends Factory
{
    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'title' => fake()->sentence(4),
            'content' => fake()->paragraph(3),
            'author_id' => Author::factory(),
        ];
    }
}
```

Factories are classes now, one per model, resolved from the model's `HasFactory` trait. Laravel
5.2 defined them all as closures in `database/factories/ModelFactory.php`.

```bash
nano database/seeders/DatabaseSeeder.php
```

```php
<?php

namespace Database\Seeders;

use App\Models\Article;
use App\Models\Author;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        Author::factory(3)
            ->has(Article::factory(2))
            ->create();
    }
}
```

##### Run it

```bash
composer test
```

##### Static analysis, while you are here

```bash
composer require --dev larastan/larastan
nano phpstan.neon
```

```neon
includes:
    - vendor/larastan/larastan/extension.neon

parameters:
    level: 8
    paths:
        - app
        - database
        - routes
        - tests
```

```bash
composer analyse
composer format
```

##### Next step: [Feature Tests](https://github.com/jp7io/laravel-apz/wiki/Feature-Tests)
