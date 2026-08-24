## Association Views

##### The authors views

```bash
mkdir -p resources/views/authors
```

They are the articles views with different fields. The finished, styled versions are in
[Tailwind CRUD](https://github.com/jp7io/laravel-apz/wiki/Tailwind-CRUD); for now the shape is
what matters.

```bash
nano resources/views/authors/form.blade.php
```

```blade
<div>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" value="{{ old('name', $author->name) }}">
    @error('name')<p>{{ $message }}</p>@enderror
</div>
<div>
    <label for="email">E-mail:</label>
    <input type="email" id="email" name="email" value="{{ old('email', $author->email) }}">
    @error('email')<p>{{ $message }}</p>@enderror
</div>
<button type="submit">{{ $submitButtonText }}</button>
```

`type="email"` is worth knowing about before you write tests: the browser refuses to submit
a value with no `@` in it, so the server never sees it. A test proving the server rejects a
bad address has to send one the browser will actually submit.

##### Add the author to the articles form

```bash
nano resources/views/articles/form.blade.php
```

```blade
<div>
    <label for="author_id">Author:</label>
    <select id="author_id" name="author_id">
        @foreach ($authors as $value => $label)
            <option value="{{ $value }}" @selected((string) old('author_id', $article->author_id) === (string) $value)>
                {{ $label }}
            </option>
        @endforeach
    </select>
</div>
```

`@selected` is a Blade directive that prints `selected` when its expression is true. The cast
to string on both sides is deliberate: `old()` returns strings from the request while the model
returns an integer, and `0 == 'anything'` used to be true in PHP 7.

##### Show the author on the article

```bash
nano resources/views/articles/show.blade.php
```

```blade
    <p>by {{ $article->author->name }}</p>
```

##### Nested resource: recommend an article

An article can be recommended to someone by e-mail. That is a resource nested under articles.

```bash
php artisan make:controller RecommendationsController
nano routes/web.php
```

```php
Route::resource('articles.recommendations', RecommendationsController::class)->only(['create', 'store']);
```

```bash
php artisan route:list --path=recommendations
```

```
GET|HEAD   articles/{article}/recommendations/create
POST       articles/{article}/recommendations
```

The `{article}` parameter is singular without being asked. Laravel 5.2 needed
`Route::singularResourceParameters()` for that; it has been the default since 5.3.

##### Next step: [Basic Template](https://github.com/jp7io/laravel-apz/wiki/Basic-Template)
