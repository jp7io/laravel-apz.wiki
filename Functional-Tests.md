## Functional Tests

##### Create a json file to simulate weather api

```bash
nano tests/_data/weather_test.json
```

```json
{"coord":{"lon":-46.65,"lat":-23.56},"sys":{"type":1,"id":4575,"message":0.0033,"country":"Brazil","sunrise":1435830559,"sunset":1435869130},"weather":[{"id":803,"main":"Clouds","description":"broken clouds","icon":"04d"}],"base":"cmc stations","main":{"temp":18,"pressure":1023,"humidity":77,"temp_min":18,"temp_max":18},"wind":{"speed":3.6,"deg":90},"clouds":{"all":75},"dt":1435842000,"id":7521912,"name":"","cod":200}
```

##### Generate test for WeatherApi

```bash
vendor/bin/codecept generate:test functional WeatherApi
```

##### Test WeatherApi update and cache

```bash
nano tests/functional/WeatherApiTest.php
```

```php
<?php

use App\WeatherApi;

class WeatherApiTest extends \Codeception\TestCase\Test
{
    /**
     * @var \FunctionalTester
     */
    protected $tester;

    protected function _before()
    {
    }

    protected function _after()
    {
    }

    // tests
    public function testUpdateFromApiWeather()
    {
        $json_test = basename(dirname(__DIR__)).'/_data/weather_test.json';
        $api = new WeatherApi;
        $data = $api->update($json_test);

        $this->assertEquals($data->temp, 18);
    }

    public function testCache()
    {
        $json_test = basename(dirname(__DIR__)).'/_data/weather_test.json';

        $api = new WeatherApi;
        $api->update($json_test);
        $update_date1 = $api->data()->updated_at;

        $api2 = new WeatherApi;
        $update_date2 = $api2->data()->updated_at;

        $this->assertEquals($update_date1, $update_date2);
    }
}
```

##### Run Redis server

```bash
redis-server
```

##### Run Codeception

```bash
vendor/bin/codecept run functional
```

```bash
Codeception PHP Testing Framework v2.1.1
Powered by PHPUnit 4.7.7 by Sebastian Bergmann and contributors.

Functional Tests (2) ------------------------------------------------------------------------------------------------------
Test update from api weather (WeatherApiTest::testUpdateFromApiWeather)                                              Ok
Test cache (WeatherApiTest::testCache)                                                                               Ok
---------------------------------------------------------------------------------------------------------------------------

Time: 239 ms, Memory: 22.50Mb

OK (2 tests, 2 assertions)
```

##### Add factory for authors and articles

```bash
nano database/factories/ModelFactory.php
```

```php
...

$factory->define(App\Author::class, function ($faker) {
    return [
        'name' => $faker->name,
        'email' => $faker->email
    ];
});

$factory->define(App\Article::class, function ($faker) {
    return [
        'title' => $faker->sentence($nbWords = 4),
        'content' => $faker->paragraph($nbSentences = 3)
    ];
});
```

##### Add helper for create an author

```bash
nano tests/_support/FunctionalTester.php
```

```php
class FunctionalTester extends \Codeception\Actor
{
    use _generated\FunctionalTesterActions;

    public function haveAuthor()
    {
        return factory(App\Author::class)->create();
    }
}
```

##### Generate test for AuthorController

```bash
vendor/bin/codecept generate:cest functional AuthorController
```

##### Tests for create and edit with author controller

```bash
nano tests/functional/AuthorControllerCest.php
```

```php
<?php
use Carbon\Carbon;

class AuthorControllerCest
{
    public function _before(FunctionalTester $I)
    {
        Artisan::call('db:truncate');
        $I->haveHttpHeader('Accept', 'application/json');
    }

    public function _after(FunctionalTester $I)
    {
    }

    // tests
    public function createAnValidAuthor(FunctionalTester $I)
    {
        $attributes = ['name' => 'Author1', 'email' => 'debug@jp7.com.br'];
        $I->sendPOST('/authors', $attributes);
        $I->sendGET('/authors');
        $I->seeResponseContainsJson($attributes);
    }

    public function createAnInvalidAuthor(FunctionalTester $I)
    {
        $attributes = ['name' => 'Author2', 'email' => 'debug'];
        $I->sendPOST('/authors', $attributes);
        $I->sendGET('/authors');
        $I->dontSeeResponseContainsJson($attributes);
    }

    public function editAnAuthorWithValidAttributes(FunctionalTester $I)
    {
        $author = $I->haveAuthor();
        $attributes = ['name' => 'Updated Author1', 'email' => 'debug+updated@jp7.com.br'];
        $I->sendPUT('/authors/' . $author->id, $attributes);
        $I->sendGET('/authors');
        $I->seeResponseContainsJson($attributes);
    }

    public function editAnAuthorWithInvalidAttributes(FunctionalTester $I)
    {
        $author = $I->haveAuthor();
        $attributes = ['id' => $author->id, 'name' => 'Updated Author2', 'email' => 'debug'];
        $I->sendPUT('/authors/' . $author->id, $attributes);
        $I->sendGET('/authors');
        $I->dontSeeResponseContainsJson($attributes);
    }
}
```

##### Run the server

```bash
php artisan serve --env=testing
```

##### Run Codeception

```bash
vendor/bin/codecept run functional
```

```bash
Codeception PHP Testing Framework v2.1.1
Powered by PHPUnit 4.7.7 by Sebastian Bergmann and contributors.

Functional Tests (6) ----------------------------------------------------------------------------------------------------------------------
Create an valid author (AuthorControllerCest::createAnValidAuthor)                                                                   Ok
Create an invalid author (AuthorControllerCest::createAnInvalidAuthor)                                                               Ok
Edit an author with valid attributes (AuthorControllerCest::editAnAuthorWithValidAttributes)                                         Ok
Edit an author with invalid attributes (AuthorControllerCest::editAnAuthorWithInvalidAttributes)                                     Ok
Test update from api weather (WeatherApiTest::testUpdateFromApiWeather)                                                              Ok
Test cache (WeatherApiTest::testCache)                                                                                               Ok
-------------------------------------------------------------------------------------------------------------------------------------------

Time: 1.6 seconds, Memory: 33.75Mb

OK (6 tests, 6 assertions)
```

##### Add functional tests to Git

```bash
git add .
git commit -m "Add functional tests"
```

##### Next step: [Acceptance Tests](https://github.com/jp7internet/laravel-apz/wiki/Acceptance-Tests)
