## Basic Template

##### Define template variable for all views

```bash
nano app/Providers/AppServiceProvider.php
```

```php
    ...
    public function boot()
    {
        view()->composer('*', function ($view) {
            $template = 'layouts.html';
            $view->with(compact('template'));
        });
    }
    ...
```

##### Create template folder and template for HTML

```bash
mkdir resources/views/layouts
nano resources/views/layouts/html.blade.php
```

```php
<!DOCTYPE html>
<html>
    <head>
        <title>Laravel Apz</title>
    </head>
    <body>
        @yield('content')
    </body>
</html>
```

##### Add the follow block to all views

```php
@extends($template)

@section('content')
    ...
@endsection
```

```bash
nano resources/views/articles/index.blade.php;  \
nano resources/views/articles/show.blade.php;   \
nano resources/views/articles/create.blade.php; \
nano resources/views/articles/edit.blade.php;   \
nano resources/views/authors/index.blade.php;   \
nano resources/views/authors/show.blade.php;    \
nano resources/views/authors/create.blade.php;  \
nano resources/views/authors/edit.blade.php;
```

##### Open some pages in the browser and check

```bash
open http://localhost:8000/articles
```

```bash
open http://localhost:8000/articles/create
```

##### Add basic template to Git

```bash
git add .
git commit -m "Add basic template"
```

##### Next step: [Bootstrap](https://github.com/jp7internet/laravel-apz/wiki/Bootstrap)
