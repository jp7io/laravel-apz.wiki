## Captcha

The reCAPTCHA integration packages for Laravel are abandoned. A custom validation rule covers
it in forty lines and adds no dependency.

##### Configure the keys

```bash
nano config/services.php
```

```php
    'recaptcha' => [
        'site_key' => env('RECAPTCHA_SITE_KEY'),
        'secret_key' => env('RECAPTCHA_SECRET_KEY'),
    ],
```

```bash
nano .env
```

```
RECAPTCHA_SITE_KEY=
RECAPTCHA_SECRET_KEY=
```

##### Write the rule

```bash
php artisan make:rule Recaptcha
nano app/Rules/Recaptcha.php
```

```php
<?php

namespace App\Rules;

use Closure;
use Illuminate\Contracts\Validation\ValidationRule;
use Illuminate\Support\Facades\Http;

/**
 * Verifies a reCAPTCHA v2 response against Google's siteverify endpoint.
 *
 * With no secret key configured the rule passes: a checkout of this repo has no keys, and
 * failing closed would make every form in the tutorial unsubmittable before step one.
 */
class Recaptcha implements ValidationRule
{
    /** Run even when the field is absent: omitting it entirely is how a bot would skip the check. */
    public bool $implicit = true;

    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        $secret = config('services.recaptcha.secret_key');

        if (blank($secret)) {
            return;
        }

        if (blank($value)) {
            $fail('Please confirm you are not a robot.');

            return;
        }

        $response = Http::asForm()
            ->timeout(5)
            ->post('https://www.google.com/recaptcha/api/siteverify', [
                'secret' => $secret,
                'response' => $value,
                'remoteip' => request()->ip(),
            ]);

        if (! $response->successful() || $response->json('success') !== true) {
            $fail('The reCAPTCHA verification failed. Please try again.');
        }
    }
}
```

Two decisions in there are worth more than the rest of the file.

**It passes when no secret is configured.** A fresh clone has no keys, and failing closed would
make every form in this tutorial unsubmittable at step one. The trade is deliberate and it is
why the setting is checked rather than assumed.

**`public bool $implicit = true`.** Without it this rule is a security hole. Laravel skips the
rules for an attribute that is absent from the request, unless the rule declares itself
implicit, so a request that simply omitted `g-recaptcha-response` walked straight past a fully
configured captcha. Adding `required` to the rule set would also close it, by making the
presence check explicit; declaring the rule implicit closes it wherever the rule is used.

##### Apply it

```bash
nano app/Http/Requests/ArticleRequest.php
```

```php
<?php

namespace App\Http\Requests;

use App\Rules\Recaptcha;
use Illuminate\Foundation\Http\FormRequest;

class ArticleRequest extends FormRequest
{
    /** @return array<string, mixed> */
    public function rules(): array
    {
        return [
            'title' => ['required', 'min:3'],
            'content' => ['required'],
            'author_id' => ['required', 'exists:authors,id'],
            'g-recaptcha-response' => [new Recaptcha],
        ];
    }
}
```

Do the same in `AuthorRequest` and `RecommendationRequest`.

##### Render the widget

```bash
nano resources/views/components/form/recaptcha.blade.php
```

```blade
@if (filled(config('services.recaptcha.site_key')))
    <div class="mb-5">
        <div class="g-recaptcha" data-sitekey="{{ config('services.recaptcha.site_key') }}"></div>
        <script src="https://www.google.com/recaptcha/api.js" async defer></script>
    </div>
@endif
```

It renders nothing without a site key, so the forms stay usable in a checkout with no
credentials. Add it to the forms:

```blade
<x-form.recaptcha />
```

##### Try it

Get a key pair from https://www.google.com/recaptcha/admin, put it in `.env`, and the widget
appears. Leave the boxes empty and the forms keep working.

##### Next step: [Asynchronous External Content](https://github.com/jp7io/laravel-apz/wiki/Asynchronous-External-Content)
