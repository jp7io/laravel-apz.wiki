## Views

The 5.2 version of this guide used `laravelcollective/html` for `Form::open()` and
`Form::text()`. That package is abandoned. Blade components replace it, and they are part of
the framework rather than a dependency.

##### Create the views directory

```bash
mkdir -p resources/views/articles
```

##### The list

```bash
nano resources/views/articles/index.blade.php
```

```blade
<h1>Articles</h1>

<a href="{{ route('articles.create') }}">New Article</a>

<table>
    @foreach ($articles as $article)
        <tr>
            <td><a href="{{ route('articles.show', $article) }}">{{ $article->title }}</a></td>
            <td><a href="{{ route('articles.edit', $article) }}">Edit</a></td>
            <td>
                <form method="POST" action="{{ route('articles.destroy', $article) }}">
                    @csrf
                    @method('DELETE')
                    <button type="submit">Delete</button>
                </form>
            </td>
        </tr>
    @endforeach
</table>
```

`route('articles.show', $article)` takes the model itself, not `$article->id`. Passing the
model lets route model binding pick the key, so changing the key later changes nothing here.

`@csrf` writes the hidden token field. `@method('DELETE')` writes a hidden `_method` field,
because a browser form can only send GET and POST.

##### The form, shared by create and edit

```bash
nano resources/views/articles/form.blade.php
```

```blade
<div>
    <label for="title">Title:</label>
    <input type="text" id="title" name="title" value="{{ old('title', $article->title) }}">
    @error('title')<p>{{ $message }}</p>@enderror
</div>
<div>
    <label for="content">Content:</label>
    <textarea id="content" name="content">{{ old('content', $article->content) }}</textarea>
    @error('content')<p>{{ $message }}</p>@enderror
</div>
<button type="submit">{{ $submitButtonText }}</button>
```

`old('title', $article->title)` is what refills the form after a failed submit: the value the
user typed if there is one, the record's value otherwise. `@error` prints the message for one
field.

##### Create

```bash
nano resources/views/articles/create.blade.php
```

```blade
<form id="articles-form" method="POST" action="{{ route('articles.store') }}">
    @csrf
    @include('articles.form', ['submitButtonText' => 'Add Article'])
</form>
```

##### Edit

```bash
nano resources/views/articles/edit.blade.php
```

```blade
<form id="articles-form" method="POST" action="{{ route('articles.update', $article) }}">
    @csrf
    @method('PATCH')
    @include('articles.form', ['submitButtonText' => 'Edit Article'])
</form>
```

##### Show

```bash
nano resources/views/articles/show.blade.php
```

```blade
<article>
    <h1>{{ $article->title }}</h1>
    <div>{{ $article->content }}</div>
</article>

<a href="{{ route('articles.index') }}">Back to articles</a>
```

##### Open it

```bash
open http://localhost:8011/articles
```

It is unstyled. That is the next few steps.

##### Next step: [Association](https://github.com/jp7io/laravel-apz/wiki/Association)
