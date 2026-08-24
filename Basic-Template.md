## Basic Template

Every view so far renders a fragment with no `<html>` around it. Laravel 5.2 solved that with
`@extends` and `@yield`. Blade components are the modern answer, and they compose better: a
component is a view that takes arguments, so the layout can decide things rather than just
provide holes.

##### Create the layout component

```bash
mkdir -p resources/views/components
nano resources/views/components/layout.blade.php
```

```blade
@props(['title' => 'Laravel Apz'])

{{--
    An ajax request gets the bare fragment, so the same route serves both a full page and the
    body of the modal. Nothing server-side has to know which one the caller wanted.
--}}
@if (request()->ajax())
    {{ $slot }}
@else
    <!DOCTYPE html>
    <html lang="en" class="h-full">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>{{ $title }}</title>
        @vite(['resources/css/app.css', 'resources/js/app.js'])
    </head>
    <body class="flex h-full flex-col bg-slate-50 text-slate-900 antialiased">
        <x-nav />

        <main id="page-content" class="mx-auto w-full max-w-5xl flex-1 px-4 py-10">
            {{ $slot }}
        </main>

        <x-modal />
    </body>
    </html>
@endif
```

Two things are doing work here.

`@props(['title' => 'Laravel Apz'])` declares an attribute with a default, so
`<x-layout title="Articles">` sets the page title and `<x-layout>` still works.

The `request()->ajax()` branch is what makes [Ajax CRUD](https://github.com/jp7io/laravel-apz/wiki/Ajax-CRUD)
possible later. An ajax request gets the bare `{{ $slot }}` and nothing else, so the same
route serves a whole page to the browser and a fragment to JavaScript. No second endpoint, and
no flag the controller has to pass.

##### Create the navbar

```bash
nano resources/views/components/nav.blade.php
```

```blade
<header class="border-b border-slate-200 bg-white">
    <nav class="mx-auto flex w-full max-w-5xl flex-wrap items-center gap-x-6 gap-y-2 px-4 py-4">
        <a href="{{ url('/') }}" class="text-lg font-semibold tracking-tight">Laravel Apz</a>

        <a href="{{ route('articles.index') }}" class="text-sm text-slate-600 hover:text-slate-900">Articles</a>
        <a href="{{ route('authors.index') }}" class="text-sm text-slate-600 hover:text-slate-900">Authors</a>

        <x-weather class="ms-auto" />
    </nav>
</header>
```

##### Wrap the views

Every page view now nests in the component. Blade finds `<x-layout>` at
`resources/views/components/layout.blade.php` by convention, with no registration anywhere.

```bash
nano resources/views/articles/index.blade.php
```

```blade
<x-layout title="Articles">
    <h1>Articles</h1>
    ...
</x-layout>
```

Do the same for the other views.

##### Look at it

```bash
open http://localhost:8011/articles
```

Chrome and a navbar, still unstyled.

##### Next step: [Tailwind](https://github.com/jp7io/laravel-apz/wiki/Tailwind)
