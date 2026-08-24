## Basic CRUD

##### Generate the model, migration and controller for articles

```bash
php artisan make:model Article --migration --controller --resource
```

`--resource` gives the controller the seven RESTful methods already stubbed out.

##### Describe the table

Migrations are anonymous classes now, and `id()` replaces `increments('id')`.

```bash
nano database/migrations/*_create_articles_table.php
```

```php
    public function up(): void
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->text('content');
            $table->timestamps();
        });
    }
```

##### Run it

```bash
php artisan migrate
```

##### Allow the fields to be mass assigned

Models live in `app/Models` and are namespaced `App\Models`.

```bash
nano app/Models/Article.php
```

```php
class Article extends Model
{
    protected $fillable = ['title', 'content'];
}
```

##### Create one from the console

```bash
php artisan tinker
```

```php
App\Models\Article::create(['title' => 'Article Title', 'content' => 'Article Content']);
```

##### Write the controller

```bash
nano app/Http/Controllers/ArticlesController.php
```

The app answers HTML and JSON from the same routes, so each method that can return either
asks the request which one it wants. That is the whole of the "API first" idea here: no
second controller, no separate routes.

```php
<?php

namespace App\Http\Controllers;

use App\Models\Article;
use Illuminate\Contracts\View\View;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class ArticlesController extends Controller
{
    /** @return View|Collection<int, Article> */
    public function index(Request $request): View|Collection
    {
        $articles = Article::all();

        if ($request->wantsJson()) {
            return $articles;
        }

        return view('articles.index', compact('articles'));
    }

    public function create(): View
    {
        return view('articles.create', ['article' => new Article]);
    }

    public function store(Request $request): Article|RedirectResponse
    {
        $article = Article::create($request->all());
        session()->flash('flash_message', 'Article was stored with success');

        if ($request->wantsJson()) {
            return $article;
        }

        return to_route('articles.index');
    }

    public function show(Request $request, Article $article): View|Article
    {
        if ($request->wantsJson()) {
            return $article;
        }

        return view('articles.show', compact('article'));
    }

    public function edit(Article $article): View
    {
        return view('articles.edit', compact('article'));
    }

    public function update(Request $request, Article $article): Article|RedirectResponse
    {
        $article->update($request->all());
        session()->flash('flash_message', 'Article was updated with success');

        if ($request->wantsJson()) {
            return $article;
        }

        return to_route('articles.index');
    }

    public function destroy(Request $request, Article $article): Response|RedirectResponse
    {
        $article->delete();
        session()->flash('flash_message', 'Article was removed with success');

        if ($request->wantsJson()) {
            return response()->noContent();
        }

        return to_route('articles.index');
    }
}
```

`Article $article` in the signature is route model binding: Laravel resolves the `{article}`
segment of the URL into the record, and answers 404 by itself when there is none.

##### Register the routes

```bash
nano routes/web.php
```

```php
<?php

use App\Http\Controllers\ArticlesController;
use Illuminate\Support\Facades\Route;

Route::view('/', 'welcome');

Route::resource('articles', ArticlesController::class);
```

Controllers are referenced by class now. The string form (`'ArticlesController'`) and the
namespace prefix that made it work were removed in Laravel 8.

##### See what that produced

```bash
php artisan route:list
```

##### Try the JSON side

```bash
curl -H 'Accept: application/json' http://localhost:8011/articles
```

##### Next step: [Validation](https://github.com/jp7io/laravel-apz/wiki/Basic-CRUD-Validation)
