## Association

Articles get an author.

##### Generate the model and migration

```bash
php artisan make:model Author --migration
```

##### Describe the authors table

```bash
nano database/migrations/*_create_authors_table.php
```

```php
    public function up(): void
    {
        Schema::create('authors', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email');
            $table->timestamps();
        });
    }
```

##### Add the foreign key to articles

The authors table has to exist before anything points at it, so this migration must sort
before the articles one. Migrations run in filename order, so rename the articles migration
to a later timestamp if it is not already.

```bash
nano database/migrations/*_create_articles_table.php
```

```php
            $table->id();
            $table->string('title');
            $table->text('content');
            $table->foreignId('author_id')->constrained()->cascadeOnDelete();
            $table->timestamps();
```

`foreignId('author_id')->constrained()` infers the `authors` table from the column name and
writes the foreign key. `cascadeOnDelete()` decides what happens to an author's articles when
the author goes: without it, deleting an author with articles fails on the constraint.

##### Rebuild

```bash
php artisan migrate:fresh
```

##### Declare both sides of the relationship

```bash
nano app/Models/Author.php
```

```php
<?php

namespace App\Models;

use Database\Factories\AuthorFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Author extends Model
{
    /** @use HasFactory<AuthorFactory> */
    use HasFactory;

    protected $fillable = ['name', 'email'];

    /** @return HasMany<Article, $this> */
    public function articles(): HasMany
    {
        return $this->hasMany(Article::class);
    }
}
```

```bash
nano app/Models/Article.php
```

```php
<?php

namespace App\Models;

use Database\Factories\ArticleFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Article extends Model
{
    /** @use HasFactory<ArticleFactory> */
    use HasFactory;

    protected $fillable = ['title', 'content', 'author_id'];

    /** @return BelongsTo<Author, $this> */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }
}
```

The return types matter to static analysis, and the `@use`/`@return` docblocks are what let
PHPStan see through the generics. Neither is decoration.

##### Try it

```bash
php artisan tinker
```

```php
$author = App\Models\Author::create(['name' => 'Ada Lovelace', 'email' => 'ada@example.com']);
$author->articles()->create(['title' => 'Notes', 'content' => 'On the analytical engine.']);
App\Models\Article::first()->author->name;
```

##### Next step: [Association Controller](https://github.com/jp7io/laravel-apz/wiki/Association-Controller)
