## Association Controller

##### Generate the authors controller

```bash
php artisan make:controller AuthorsController --resource
```

##### Write it

It is the articles controller with a different model. The one thing worth copying exactly is
`email:filter`.

```bash
nano app/Http/Controllers/AuthorsController.php
```

```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\AuthorRequest;
use App\Models\Author;
use Illuminate\Contracts\View\View;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class AuthorsController extends Controller
{
    /** @return View|Collection<int, Author> */
    public function index(Request $request): View|Collection
    {
        $authors = Author::orderBy('name')->get();

        if ($request->wantsJson()) {
            return $authors;
        }

        return view('authors.index', compact('authors'));
    }

    public function create(): View
    {
        return view('authors.create', ['author' => new Author]);
    }

    public function store(AuthorRequest $request): Author|RedirectResponse
    {
        $author = Author::create($request->validated());
        session()->flash('flash_message', 'Author was stored with success');

        if ($request->wantsJson()) {
            return $author;
        }

        return to_route('authors.index');
    }

    public function show(Request $request, Author $author): View|Author
    {
        if ($request->wantsJson()) {
            return $author;
        }

        return view('authors.show', compact('author'));
    }

    public function edit(Author $author): View
    {
        return view('authors.edit', compact('author'));
    }

    public function update(AuthorRequest $request, Author $author): Author|RedirectResponse
    {
        $author->update($request->validated());
        session()->flash('flash_message', 'Author was updated with success');

        if ($request->wantsJson()) {
            return $author;
        }

        return to_route('authors.index');
    }

    public function destroy(Request $request, Author $author): Response|RedirectResponse
    {
        $author->delete();
        session()->flash('flash_message', 'Author was removed with success');

        if ($request->wantsJson()) {
            return response()->noContent();
        }

        return to_route('authors.index');
    }
}
```

##### Its form request

```bash
php artisan make:request AuthorRequest
nano app/Http/Requests/AuthorRequest.php
```

```php
<?php

namespace App\Http\Requests;

use App\Rules\Recaptcha;
use Illuminate\Foundation\Http\FormRequest;

class AuthorRequest extends FormRequest
{
    /** @return array<string, mixed> */
    public function rules(): array
    {
        return [
            'name' => ['required'],
            'email' => ['required', 'email:filter'],
            'g-recaptcha-response' => [new Recaptcha],
        ];
    }
}
```

Laravel's bare `email` rule is RFC validation, which accepts `debug@debug` as a valid address.
These addresses get posted to, so `email:filter` is the rule that belongs here: it is
`filter_var` with `FILTER_VALIDATE_EMAIL`, which is what the `email` rule meant in Laravel 5.2.

##### Let articles choose an author

```bash
nano app/Http/Controllers/ArticlesController.php
```

```php
    public function create(): View
    {
        return view('articles.create', [
            'article' => new Article,
            'authors' => Author::orderBy('name')->pluck('name', 'id'),
        ]);
    }

    public function edit(Article $article): View
    {
        return view('articles.edit', [
            'article' => $article,
            'authors' => Author::orderBy('name')->pluck('name', 'id'),
        ]);
    }
```

`pluck('name', 'id')` replaces 5.2's `lists('name', 'id')`, which was removed in Laravel 5.3.

##### Validate the author

```bash
nano app/Http/Requests/ArticleRequest.php
```

```php
            'author_id' => ['required', 'exists:authors,id'],
```

`exists` is what stops a hand-crafted request pointing an article at an author that was never
there.

##### Load the relationship with the list

```bash
nano app/Http/Controllers/ArticlesController.php
```

```php
        $articles = Article::with('author')->get();
```

Without `with('author')`, rendering the author's name in a list of 20 articles runs 21
queries. This is the n+1 problem, and eager loading is the whole fix.

##### Register the routes

```bash
nano routes/web.php
```

```php
Route::resource('authors', AuthorsController::class);
```

##### Next step: [Association Views](https://github.com/jp7io/laravel-apz/wiki/Association-Views)
