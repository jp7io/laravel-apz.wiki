## Feature Tests

A feature test sends a real request through the whole framework and asserts on the response.
No browser and no extra tooling: it is PHPUnit driving the application in process.

##### The articles

```bash
nano tests/Feature/ArticlesTest.php
```

```php
<?php

namespace Tests\Feature;

use App\Models\Article;
use App\Models\Author;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ArticlesTest extends TestCase
{
    use RefreshDatabase;

    public function test_it_lists_articles_with_their_author(): void
    {
        $author = Author::factory()->create();
        $article = Article::factory()->for($author)->create();

        $this->get(route('articles.index'))
            ->assertOk()
            ->assertSee($article->title)
            ->assertSee($author->name);
    }

    public function test_it_serves_the_list_as_json(): void
    {
        $article = Article::factory()->create();

        $this->getJson(route('articles.index'))
            ->assertOk()
            ->assertJsonFragment(['title' => $article->title]);
    }

    public function test_it_creates_an_article_with_valid_attributes(): void
    {
        $author = Author::factory()->create();
        $attributes = ['title' => 'Article Title', 'content' => 'The new text!', 'author_id' => $author->id];

        $this->post(route('articles.store'), $attributes)
            ->assertRedirect(route('articles.index'))
            ->assertSessionHas('flash_message', 'Article was stored with success');

        $this->assertDatabaseHas('articles', $attributes);
    }

    public function test_it_rejects_a_title_shorter_than_three_characters(): void
    {
        $author = Author::factory()->create();

        $this->postJson(route('articles.store'), ['title' => '12', 'content' => '', 'author_id' => $author->id])
            ->assertUnprocessable()
            ->assertJsonValidationErrors(['title', 'content']);

        $this->assertDatabaseEmpty('articles');
    }

    public function test_it_rejects_an_author_that_does_not_exist(): void
    {
        $this->postJson(route('articles.store'), ['title' => 'A title', 'content' => 'Text', 'author_id' => 404])
            ->assertUnprocessable()
            ->assertJsonValidationErrors('author_id');
    }

    public function test_it_shows_an_article(): void
    {
        $article = Article::factory()->create();

        $this->get(route('articles.show', $article))
            ->assertOk()
            ->assertSee($article->title)
            ->assertSee($article->content);
    }

    public function test_it_updates_an_article(): void
    {
        $article = Article::factory()->create();

        $this->patch(route('articles.update', $article), [
            'title' => 'A better title',
            'content' => 'The updated text!',
            'author_id' => $article->author_id,
        ])->assertRedirect(route('articles.index'));

        $this->assertDatabaseHas('articles', ['id' => $article->id, 'title' => 'A better title']);
    }

    public function test_it_rejects_an_update_with_empty_content(): void
    {
        $article = Article::factory()->create();

        $this->patchJson(route('articles.update', $article), [
            'title' => 'Invalid article',
            'content' => '',
            'author_id' => $article->author_id,
        ])->assertUnprocessable()->assertJsonValidationErrors('content');

        $this->assertDatabaseHas('articles', ['id' => $article->id, 'title' => $article->title]);
    }

    public function test_it_deletes_an_article(): void
    {
        $article = Article::factory()->create();

        $this->deleteJson(route('articles.destroy', $article))->assertNoContent();

        $this->assertDatabaseEmpty('articles');
    }

    public function test_deleting_an_author_takes_their_articles_with_them(): void
    {
        $article = Article::factory()->create();

        $this->delete(route('authors.destroy', $article->author))->assertRedirect(route('authors.index'));

        $this->assertDatabaseEmpty('articles');
    }
}
```

`RefreshDatabase` migrates once and wraps each test in a transaction that is rolled back, so
tests cannot see each other's rows.

`get()` and `getJson()` are the two content types the controller branches on, so both need
covering: a bug in the `wantsJson()` branch is invisible to a test that only asks for HTML.

##### The authors

```bash
nano tests/Feature/AuthorsTest.php
```

```php
<?php

namespace Tests\Feature;

use App\Models\Author;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AuthorsTest extends TestCase
{
    use RefreshDatabase;

    public function test_it_lists_authors(): void
    {
        $author = Author::factory()->create();

        $this->get(route('authors.index'))
            ->assertOk()
            ->assertSee($author->name);
    }

    public function test_it_serves_the_list_as_json(): void
    {
        $author = Author::factory()->create();

        $this->getJson(route('authors.index'))
            ->assertOk()
            ->assertJsonFragment(['name' => $author->name, 'email' => $author->email]);
    }

    public function test_it_creates_an_author_with_valid_attributes(): void
    {
        $attributes = ['name' => 'Author1', 'email' => 'debug@jp7.com.br'];

        $this->postJson(route('authors.store'), $attributes)->assertCreated();

        $this->assertDatabaseHas('authors', $attributes);
    }

    public function test_it_rejects_an_author_with_an_invalid_email(): void
    {
        $attributes = ['name' => 'Author2', 'email' => 'debug'];

        $this->postJson(route('authors.store'), $attributes)
            ->assertUnprocessable()
            ->assertJsonValidationErrors('email');

        $this->assertDatabaseEmpty('authors');
    }

    public function test_it_updates_an_author_with_valid_attributes(): void
    {
        $author = Author::factory()->create();
        $attributes = ['name' => 'Updated Author1', 'email' => 'debug+updated@jp7.com.br'];

        $this->patchJson(route('authors.update', $author), $attributes)->assertOk();

        $this->assertDatabaseHas('authors', $attributes + ['id' => $author->id]);
    }

    public function test_it_rejects_an_update_with_an_invalid_email(): void
    {
        $author = Author::factory()->create();

        $this->patchJson(route('authors.update', $author), ['name' => 'Updated Author2', 'email' => 'debug'])
            ->assertUnprocessable()
            ->assertJsonValidationErrors('email');

        $this->assertDatabaseHas('authors', ['id' => $author->id, 'name' => $author->name]);
    }

    public function test_it_deletes_an_author(): void
    {
        $author = Author::factory()->create();

        $this->delete(route('authors.destroy', $author))->assertRedirect(route('authors.index'));

        $this->assertDatabaseEmpty('authors');
    }
}
```

##### The mailer

```bash
nano tests/Feature/RecommendationsTest.php
```

```php
<?php

namespace Tests\Feature;

use App\Mail\ArticleRecommendation;
use App\Models\Article;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Mail;
use Tests\TestCase;

class RecommendationsTest extends TestCase
{
    use RefreshDatabase;

    public function test_it_queues_the_recommendation(): void
    {
        Mail::fake();
        $article = Article::factory()->create();

        $this->post(route('articles.recommendations.store', $article), ['email' => 'friend@jp7.com.br'])
            ->assertRedirect(route('articles.index'))
            ->assertSessionHas('flash_message', 'Your recommendation was sent');

        Mail::assertQueued(
            ArticleRecommendation::class,
            fn (ArticleRecommendation $mail): bool => $mail->hasTo('friend@jp7.com.br')
                && $mail->article->is($article),
        );
    }

    public function test_it_rejects_an_invalid_email(): void
    {
        Mail::fake();
        $article = Article::factory()->create();

        $this->postJson(route('articles.recommendations.store', $article), ['email' => 'debug'])
            ->assertUnprocessable()
            ->assertJsonValidationErrors('email');

        Mail::assertNothingQueued();
    }

    public function test_the_email_links_back_to_the_article(): void
    {
        $article = Article::factory()->create();

        $rendered = (new ArticleRecommendation($article))->render();

        $this->assertStringContainsString(route('articles.show', $article), $rendered);
        $this->assertStringContainsString($article->title, $rendered);
    }
}
```

`Mail::fake()` swaps the mailer for one that records. `assertQueued` rather than `assertSent`,
because the mailable implements `ShouldQueue` and nothing is sent during the request.

The third test renders the mailable and asserts on the markup, which catches a broken link in
the e-mail body that the queue assertion cannot see.

##### The fragment

```bash
nano tests/Feature/AjaxFragmentTest.php
```

```php
<?php

namespace Tests\Feature;

use App\Models\Author;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

/** The one route serves a full page and the body of the modal; only the request headers differ. */
class AjaxFragmentTest extends TestCase
{
    use RefreshDatabase;

    public function test_a_normal_request_gets_the_whole_document(): void
    {
        Author::factory()->create();

        $this->get(route('articles.create'))
            ->assertOk()
            ->assertSee('<!DOCTYPE html>', false)
            ->assertSee('id="articles-form"', false);
    }

    public function test_an_ajax_request_gets_only_the_fragment(): void
    {
        Author::factory()->create();

        $this->get(route('articles.create'), ['X-Requested-With' => 'XMLHttpRequest'])
            ->assertOk()
            ->assertSee('id="articles-form"', false)
            ->assertDontSee('<!DOCTYPE html>', false);
    }
}
```

##### The captcha

```bash
nano tests/Feature/RecaptchaTest.php
```

```php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

/** The rule gating a real form, as opposed to the rule in isolation. */
class RecaptchaTest extends TestCase
{
    use RefreshDatabase;

    private const AUTHOR = ['name' => 'Author1', 'email' => 'debug@jp7.com.br'];

    public function test_a_form_is_refused_when_google_rejects_the_response(): void
    {
        config(['services.recaptcha.secret_key' => 'secret']);
        Http::fake(['www.google.com/recaptcha/api/siteverify' => Http::response(['success' => false])]);

        $this->postJson(route('authors.store'), self::AUTHOR + ['g-recaptcha-response' => 'a-response'])
            ->assertUnprocessable()
            ->assertJsonValidationErrors('g-recaptcha-response');

        $this->assertDatabaseEmpty('authors');
    }

    public function test_a_form_is_refused_when_the_box_was_not_ticked(): void
    {
        config(['services.recaptcha.secret_key' => 'secret']);

        $this->postJson(route('authors.store'), self::AUTHOR)
            ->assertUnprocessable()
            ->assertJsonValidationErrors('g-recaptcha-response');
    }

    public function test_a_form_goes_through_when_google_accepts(): void
    {
        config(['services.recaptcha.secret_key' => 'secret']);
        Http::fake(['www.google.com/recaptcha/api/siteverify' => Http::response(['success' => true])]);

        $this->postJson(route('authors.store'), self::AUTHOR + ['g-recaptcha-response' => 'a-response'])
            ->assertCreated();

        $this->assertDatabaseHas('authors', self::AUTHOR);
    }

    public function test_the_widget_renders_only_when_a_site_key_is_configured(): void
    {
        $this->get(route('authors.create'))->assertDontSee('g-recaptcha', false);

        config(['services.recaptcha.site_key' => 'a-site-key']);

        $this->get(route('authors.create'))
            ->assertSee('g-recaptcha', false)
            ->assertSee('a-site-key', false);
    }
}
```

The second test is the one that matters. It is what fails when the rule stops being implicit,
which is the difference between a working captcha and a decorative one.

##### The unit tests

```bash
nano tests/Unit/WeatherApiTest.php
```

```php
<?php

namespace Tests\Unit;

use App\Services\WeatherApi;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

class WeatherApiTest extends TestCase
{
    protected function setUp(): void
    {
        parent::setUp();

        config(['services.openweather.key' => 'test-key', 'services.openweather.city' => 'Sao Paulo,br']);
    }

    public function test_it_reads_the_temperature_from_the_api(): void
    {
        Http::fake(['api.openweathermap.org/*' => Http::response(['name' => 'Sao Paulo', 'main' => ['temp' => 18]])]);

        $weather = app(WeatherApi::class)->refresh();

        $this->assertNotNull($weather);
        $this->assertSame('Sao Paulo', $weather->city);
        $this->assertSame(18.0, $weather->temperature);
    }

    public function test_it_serves_the_cached_reading_without_calling_the_api_again(): void
    {
        Http::fake(['api.openweathermap.org/*' => Http::response(['name' => 'Sao Paulo', 'main' => ['temp' => 18]])]);

        $api = app(WeatherApi::class);
        $first = $api->current();
        $second = $api->current();

        $this->assertNotNull($first);
        $this->assertNotNull($second);
        $this->assertEquals($first->updatedAt, $second->updatedAt);
        Http::assertSentCount(1);
    }

    public function test_it_returns_nothing_when_no_key_is_configured(): void
    {
        config(['services.openweather.key' => null]);
        Http::fake();

        $this->assertNull(app(WeatherApi::class)->current());
        Http::assertNothingSent();
    }

    public function test_a_refresh_without_a_key_does_not_dial_out_either(): void
    {
        config(['services.openweather.key' => null]);
        Http::fake();

        $this->assertNull(app(WeatherApi::class)->refresh());
        $this->assertSame(Command::FAILURE, Artisan::call('weather:update'));
        Http::assertNothingSent();
    }

    public function test_it_caches_a_failure_so_a_broken_upstream_is_not_re_dialled(): void
    {
        Http::fake(['api.openweathermap.org/*' => Http::response(status: 500)]);

        $api = app(WeatherApi::class);

        $this->assertNull($api->current());
        $this->assertNull($api->current());
        Http::assertSentCount(1);
    }

    public function test_a_failed_refresh_keeps_the_last_known_reading(): void
    {
        Http::fake(['api.openweathermap.org/*' => Http::sequence()
            ->push(['name' => 'Sao Paulo', 'main' => ['temp' => 18]])
            ->pushStatus(500)]);

        $api = app(WeatherApi::class);
        $api->refresh();

        $this->assertNull($api->refresh());
        $this->assertSame(18.0, Cache::get('weather.current')['temperature']);
    }
}
```

`Http::fake()` does not stack. A second call does not replace the first stub, so a test that
needs a success and then a failure has to say `Http::sequence()`.

```bash
nano tests/Unit/RecaptchaRuleTest.php
```

```php
<?php

namespace Tests\Unit;

use App\Rules\Recaptcha;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Validator;
use Tests\TestCase;

class RecaptchaRuleTest extends TestCase
{
    public function test_it_passes_when_no_secret_key_is_configured(): void
    {
        config(['services.recaptcha.secret_key' => null]);
        Http::fake();

        $this->assertTrue($this->validate(null));
        Http::assertNothingSent();
    }

    public function test_it_fails_when_configured_and_the_box_was_not_ticked(): void
    {
        config(['services.recaptcha.secret_key' => 'secret']);

        $this->assertFalse($this->validate(null));
    }

    public function test_it_passes_when_google_accepts_the_response(): void
    {
        config(['services.recaptcha.secret_key' => 'secret']);
        Http::fake(['www.google.com/recaptcha/api/siteverify' => Http::response(['success' => true])]);

        $this->assertTrue($this->validate('a-response'));
    }

    public function test_it_fails_when_google_rejects_the_response(): void
    {
        config(['services.recaptcha.secret_key' => 'secret']);
        Http::fake(['www.google.com/recaptcha/api/siteverify' => Http::response(['success' => false])]);

        $this->assertFalse($this->validate('a-response'));
    }

    private function validate(?string $value): bool
    {
        return Validator::make(
            ['g-recaptcha-response' => $value],
            ['g-recaptcha-response' => [new Recaptcha]],
        )->passes();
    }
}
```

##### Run them

```bash
composer test
composer test:unit
composer test:feature
```

##### Next step: [Browser Tests](https://github.com/jp7io/laravel-apz/wiki/Browser-Tests)
