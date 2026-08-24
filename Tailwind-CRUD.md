## Tailwind CRUD

Utility classes repeated across six form fields get old fast. Blade components are the fix:
write the classes once, use the component everywhere.

##### A field wrapper

```bash
mkdir -p resources/views/components/form
nano resources/views/components/form/field.blade.php
```

```blade
@props(['name', 'label'])

<div class="mb-5">
    <label for="{{ $name }}" class="mb-1.5 block text-sm font-medium text-slate-700">{{ $label }}</label>
    {{ $slot }}
    @error($name)
        <p class="mt-1.5 text-sm text-red-600">{{ $message }}</p>
    @enderror
</div>
```

##### The inputs

```bash
nano resources/views/components/form/input.blade.php
```

```blade
@props(['name', 'value' => null])

<input
    id="{{ $name }}"
    name="{{ $name }}"
    value="{{ old($name, $value) }}"
    {{ $attributes->merge([
        'type' => 'text',
        'class' => 'block w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 focus:outline-none',
    ]) }}
>
```

`$attributes->merge([...])` is the part worth understanding. Anything the caller passes that
is not a declared prop lands in `$attributes`, and `merge` combines it with the defaults, so
`<x-form.input name="email" type="email" required />` overrides `type` and keeps the classes.

```bash
nano resources/views/components/form/textarea.blade.php
```

```blade
@props(['name', 'value' => null])

<textarea
    id="{{ $name }}"
    name="{{ $name }}"
    {{ $attributes->merge([
        'rows' => 5,
        'class' => 'block w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 focus:outline-none',
    ]) }}
>{{ old($name, $value) }}</textarea>
```

```bash
nano resources/views/components/form/select.blade.php
```

```blade
@props(['name', 'options', 'selected' => null])

<select
    id="{{ $name }}"
    name="{{ $name }}"
    {{ $attributes->merge([
        'class' => 'block w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 focus:outline-none',
    ]) }}
>
    @foreach ($options as $value => $label)
        <option value="{{ $value }}" @selected((string) old($name, $selected) === (string) $value)>{{ $label }}</option>
    @endforeach
</select>
```

##### A button that is sometimes a link

```bash
nano resources/views/components/button.blade.php
```

```blade
@props(['variant' => 'primary'])

@php($classes = 'inline-flex items-center justify-center rounded-lg px-3.5 py-2 text-sm font-medium shadow-sm transition '.[
    'primary' => 'bg-indigo-600 text-white hover:bg-indigo-500',
    'secondary' => 'border border-slate-300 bg-white text-slate-700 hover:bg-slate-50',
    'danger' => 'border border-red-200 bg-red-50 text-red-700 hover:bg-red-100',
][$variant])

@if ($attributes->has('href'))
    <a {{ $attributes->merge(['class' => $classes]) }}>{{ $slot }}</a>
@else
    <button {{ $attributes->merge(['type' => 'submit', 'class' => $classes]) }}>{{ $slot }}</button>
@endif
```

The `$attributes->has('href')` branch is there because "Edit" and "Delete" sit next to each
other and have to look alike, while one is a link and the other submits a form. Rendering the
right element rather than styling an `<a>` to look like a button keeps the keyboard and screen
reader behaviour correct.

##### Rewrite the article form with them

```bash
nano resources/views/articles/form.blade.php
```

```blade
<x-alert />

<x-form.field name="title" label="Title">
    <x-form.input name="title" :value="$article->title" />
</x-form.field>

<x-form.field name="content" label="Content">
    <x-form.textarea name="content" :value="$article->content" />
</x-form.field>

<x-form.field name="author_id" label="Author">
    <x-form.select name="author_id" :options="$authors" :selected="$article->author_id" />
</x-form.field>

<x-form.recaptcha />

<x-button>{{ $submitButtonText }}</x-button>
```

##### And the list

```bash
nano resources/views/articles/index.blade.php
```

```blade
<x-layout title="Articles">
    <x-alert />

    <div class="mb-6 flex items-center justify-between">
        <h1 class="text-2xl font-semibold tracking-tight">Articles</h1>
        <x-button href="{{ route('articles.create') }}" data-remote>New Article</x-button>
    </div>

    <div class="overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm">
        <table class="w-full text-left text-sm">
            <thead class="border-b border-slate-200 bg-slate-50 text-xs uppercase tracking-wide text-slate-500">
                <tr>
                    <th class="px-4 py-3 font-medium">Title</th>
                    <th class="px-4 py-3 font-medium">Author</th>
                    <th class="px-4 py-3 font-medium text-right">Actions</th>
                </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
                @forelse ($articles as $article)
                    <tr>
                        <td class="px-4 py-3">
                            <a href="{{ route('articles.show', $article) }}" class="font-medium text-indigo-600 hover:text-indigo-500">{{ $article->title }}</a>
                        </td>
                        <td class="px-4 py-3 text-slate-600">{{ $article->author->name }}</td>
                        <td class="px-4 py-3">
                            <div class="flex items-center justify-end gap-2">
                                <x-button href="{{ route('articles.edit', $article) }}" variant="secondary">Edit</x-button>
                                <x-button href="{{ route('articles.recommendations.create', $article) }}" variant="secondary">Recommend</x-button>
                                <form method="POST" action="{{ route('articles.destroy', $article) }}">
                                    @csrf
                                    @method('DELETE')
                                    <x-button variant="danger">Delete</x-button>
                                </form>
                            </div>
                        </td>
                    </tr>
                @empty
                    <tr>
                        <td colspan="3" class="px-4 py-8 text-center text-slate-500">No articles yet.</td>
                    </tr>
                @endforelse
            </tbody>
        </table>
    </div>
</x-layout>
```

##### The authors views

```bash
nano resources/views/authors/form.blade.php
```

```blade
<x-alert />

<x-form.field name="name" label="Name">
    <x-form.input name="name" :value="$author->name" />
</x-form.field>

<x-form.field name="email" label="E-mail">
    <x-form.input name="email" type="email" :value="$author->email" />
</x-form.field>

<x-form.recaptcha />

<x-button>{{ $submitButtonText }}</x-button>
```

The remaining views follow the same shape and are in the repository.

##### Look at it

```bash
open http://localhost:8011/articles
```

##### Next step: [Alerts](https://github.com/jp7io/laravel-apz/wiki/Alerts)
