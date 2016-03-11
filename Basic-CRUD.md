## Basic CRUD

##### Generate model and migration for articles

```bash
php artisan make:model Article --migration
```

##### Add custom fields to migration up

```bash
nano database/migrations/*create_articles_table.php
```

```php
    ...
    public function up()
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->increments('id');
            $table->string('title');
            $table->text('content');
            $table->timestamps();
        });
    }
    ...
```

##### Migrate database

```bash
php artisan migrate
```

##### Add list of fields that can be mass assign

```bash
nano app/Article.php
```

```php
class Article extends Model
{
    protected $fillable = ['title', 'content'];
}
```

##### Create article using console

```bash
php artisan tinker
```

```bash
App\Article::create(['title' => 'Article Title', 'content' => 'Article Content']);
```

##### Generate articles controller

```bash
php artisan make:controller ArticlesController
```

##### Add basic RESTfull methods for articles controller

```bash
nano app/Http/Controllers/ArticlesController.php
```

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Http\Requests;
use App\Http\Controllers\Controller;
use App\Article;

class ArticlesController extends Controller
{

    public function index()
    {
        return Article::all();
    }

    public function store(Request $request)
    {
        return Article::create($request->all());
    }

    public function show(Article $article)
    {
        return $article;
    }

    public function update(Request $request, Article $article)
    {
        $article->update($request->all());
        return $article;
    }

    public function destroy(Article $article)
    {
        return (string) $article->delete();
    }

}
```

##### Add routes for articles

```bash
nano app/Http/routes.php
```

```php
Route::singularResourceParameters();
...
Route::resource('articles', 'ArticlesController');
```

##### Start the server

```bash
php artisan serve
```

##### Create article using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:8000/articles \
     --data "title=Article Title" \
     --data "content=Article Content"
```

```bash
{"title":"Article Title","content":"Article Content"...}
```

##### List articles and check if the new record was created

```bash
curl -H "Accept: application/json" http://localhost:8000/articles
```

##### Show specific article

```bash
curl -H "Accept: application/json" http://localhost:8000/articles/1
```

##### Update an article

```bash
curl -X PATCH \
     -H "Accept: application/json" \
     --data "title=Edited Article Title" \
     http://localhost:8000/articles/1
```

##### Remove article using cURL

```bash
curl -X DELETE \
     -H "Accept: application/json" \
     http://localhost:8000/articles/1
```

##### Add basic CRUD to Git

```bash
git add .
git commit -m "Add articles basic CRUD"
```

##### Next step: [Validation](https://github.com/jp7internet/laravel-apz/wiki/Basic-CRUD-Validation)
