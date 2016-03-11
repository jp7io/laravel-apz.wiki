## Welcome Page

##### Change welcome view

```bash
nano resources/views/welcome.blade.php
```

```php
@extends($template)

@section('content')
    <div class="jumbotron">
        <h1>Laravel Apz</h1>
        <p>The guide to build a Laravel 5.2 app from a to z.</p>
        <p>
            <a href="https://github.com/jp7internet/laravel-apz" role="button" class="btn btn-lg btn-primary">View On GitHub</a>
        </p>
    </div>
@endsection
```

##### Check if there is welcome route

```bash
nano app/Http/routes.php
```

```php
Route::get('/', function () {
    return view('welcome');
});
```

##### Run the server

```bash
php artisan serve
```

##### Check the welcome page

```bash
open http://localhost:8000/
```

##### Add welcome to git

```bash
git add .
git commit -m "Add welcome page"
```

##### Next step: [Ajax CRUD](https://github.com/jp7internet/laravel-apz/wiki/Ajax-CRUD)
