## Welcome Page

##### Replace the installer's landing page

```bash
nano resources/views/welcome.blade.php
```

```blade
<x-layout>
    <div class="rounded-2xl border border-slate-200 bg-white px-8 py-14 text-center shadow-sm">
        <h1 class="text-4xl font-semibold tracking-tight">Laravel Apz</h1>
        <p class="mt-3 text-slate-600">The guide to build a Laravel app from a to z.</p>
        <x-button href="https://github.com/jp7io/laravel-apz" class="mt-8">View on GitHub</x-button>
    </div>
</x-layout>
```

##### Point the root route at it

```bash
nano routes/web.php
```

```php
Route::view('/', 'welcome');
```

`Route::view()` is the shorthand for a route that renders a view and nothing else. The 5.2
version wrote a closure returning `view('welcome')`, which does the same thing with more
ceremony.

##### Look at it

```bash
open http://localhost:8011
```

##### Next step: [Ajax CRUD](https://github.com/jp7io/laravel-apz/wiki/Ajax-CRUD)
