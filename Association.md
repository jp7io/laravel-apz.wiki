## Association

##### Generate basic model and migration for authors

```bash
php artisan make:model Author --migration
```

##### Add custom fields and associations to migration up

```bash
nano database/migrations/*create_authors_table.php
```

```php
    ...
    public function up()
    {
        Schema::create('authors', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->string('email');
            $table->timestamps();
        });

        Schema::table('articles', function (Blueprint $table) {
            $table->integer('author_id')->unsigned()->index()->default(1);
            $table->foreign('author_id')
                ->references('id')
                ->on('authors');
        });
    }
    ...
```

##### Migrate database

```bash
php artisan migrate
```

##### Add mass assign fields and get method for articles

```bash
nano app/Author.php
```

```php
...
class Author extends Model
{
    protected $fillable = ['name', 'email'];

    public function articles()
    {
        return $this->hasMany('App\Article');
    }
}
```

##### Add author_id to mass assign on articles model and add get author

```bash
nano app/Article.php
```

```php
class Article extends Model
{
    protected $fillable = ['title', 'content', 'author_id'];

    public function author()
    {
        return $this->belongsTo('App\Author');
    }
}
```

##### Open console

```bash
php artisan tinker
```

##### Create author

```bash
$author = App\Author::create(['name' => 'Author Name', 'email' => 'email@domain.local']);
```

##### Add author to existing article

```bash
$article = App\Article::first();
$article->update(['author_id' => $author->id]);
```

##### Update all articles to have a existing author

```bash
App\Article::query()->update(['author_id' => App\Author::first()->id]);
```

##### Add association to Git

```bash
git add .
git commit -m "Add authors associations"
```

##### Next step: [Association Controller](https://github.com/jp7internet/laravel-apz/wiki/Association-Controller)
