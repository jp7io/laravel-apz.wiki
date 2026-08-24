## Send Email Views

##### The message body

```bash
nano resources/views/emails/article.blade.php
```

```blade
<x-mail::message>
Dear friend,

Check this great article: [{{ $article->title }}]({{ route('articles.show', $article) }})

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

`<x-mail::message>` is one of the mail components the framework ships. It renders markdown
into a responsive HTML e-mail with inlined CSS, and produces a plain-text alternative from the
same source. Nothing to install and nothing to publish, unless you want to restyle it:

```bash
php artisan vendor:publish --tag=laravel-mail
```

##### The form

```bash
nano resources/views/recommendations/create.blade.php
```

```blade
<x-layout title="Recommend an article">
    <x-alert />

    <h2 class="mb-6 text-xl font-semibold tracking-tight">Recommend "{{ $article->title }}" by e-mail</h2>

    <form id="recommendations-form" method="POST" action="{{ route('articles.recommendations.store', $article) }}">
        @csrf

        <x-form.field name="email" label="E-mail">
            <x-form.input name="email" type="email" />
        </x-form.field>

        <x-form.recaptcha />

        <x-button>Send Recommendation</x-button>
    </form>
</x-layout>
```

##### Link to it from the list

```blade
<x-button href="{{ route('articles.recommendations.create', $article) }}" variant="secondary">Recommend</x-button>
```

##### Preview it without sending anything

A mailable can be returned straight from a route, which renders it in the browser:

```php
Route::get('/preview', fn () => new App\Mail\ArticleRecommendation(App\Models\Article::first()));
```

Delete the route once you have looked. Better still, assert on it in a test instead, which is
what [Feature Tests](https://github.com/jp7io/laravel-apz/wiki/Feature-Tests) does.

##### Send one

Submit the form, then:

```bash
tail -f storage/logs/laravel.log
```

##### Next step: [Jobs Queue](https://github.com/jp7io/laravel-apz/wiki/Jobs-Queue)
