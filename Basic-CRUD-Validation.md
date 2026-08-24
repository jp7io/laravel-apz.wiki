## Validation

##### Generate a form request

```bash
php artisan make:request ArticleRequest
```

A form request validates before the controller method runs. If it fails, the caller gets a
redirect back with the errors in the session, or a 422 with a JSON body when it asked for
JSON. The controller never sees an invalid request, so it needs no guard clause.

##### Write the rules

```bash
nano app/Http/Requests/ArticleRequest.php
```

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class ArticleRequest extends FormRequest
{
    /** @return array<string, mixed> */
    public function rules(): array
    {
        return [
            'title' => ['required', 'min:3'],
            'content' => ['required'],
        ];
    }
}
```

There is no `authorize()` method. It defaults to true in Laravel 10 and later, so writing one
that returns true adds nothing.

##### Ask for it in the controller

```bash
nano app/Http/Controllers/ArticlesController.php
```

```php
use App\Http\Requests\ArticleRequest;

    public function store(ArticleRequest $request): Article|RedirectResponse
    {
        $article = Article::create($request->validated());
        ...
    }

    public function update(ArticleRequest $request, Article $article): Article|RedirectResponse
    {
        $article->update($request->validated());
        ...
    }
```

`validated()` rather than `all()`: it returns only the fields the rules covered, so a field
nobody validated cannot reach the model.

##### Check it

```bash
curl -H 'Accept: application/json' -X POST http://localhost:8011/articles -d 'title=ab'
```

```json
{"message":"The title field must be at least 3 characters. (and 1 more error)","errors":{...}}
```

##### Next step: [Views](https://github.com/jp7io/laravel-apz/wiki/Basic-CRUD-Views)
