## Alerts

Two things need saying on screen: validation failures, and confirmation that something worked.

##### The component

```bash
nano resources/views/components/alert.blade.php
```

```blade
<div id="alert-box" @class([
    'mb-6 rounded-lg border border-red-200 bg-red-50 px-4 py-3 text-red-800',
    'hidden' => $errors->isEmpty(),
])>
    <p class="font-semibold">Ops...</p>
    <ul class="mt-1 list-disc space-y-0.5 ps-5 text-sm">
        @foreach ($errors->all() as $error)
            <li>{{ $error }}</li>
        @endforeach
    </ul>
</div>

@if (session('flash_message'))
    <div id="flash-message" class="mb-6 rounded-lg border border-sky-200 bg-sky-50 px-4 py-3 text-sky-800">
        {{ session('flash_message') }}
    </div>
@endif
```

The error box renders on every page and hides itself when there is nothing to say. That looks
wasteful and is deliberate: [Ajax CRUD](https://github.com/jp7io/laravel-apz/wiki/Ajax-CRUD)
fills this element from JavaScript after a failed submit, so it has to be in the document
before the failure happens.

`@class([...])` is a Blade directive that takes a map of class to condition and emits the ones
that are true, which beats interpolating a ternary into a class attribute.

`$errors` is always defined in a view. Laravel shares it from the session on every request, so
there is no need to check whether it exists.

##### Flash a message from the controller

```php
        session()->flash('flash_message', 'Article was stored with success');
```

`flash()` rather than `->with()` on the redirect, because these controllers also return JSON.
Flashing directly means the message is waiting in the session whichever branch returns, which
is what lets the ajax path show it after a JSON response.

##### Use it

```bash
nano resources/views/articles/index.blade.php
```

```blade
<x-layout title="Articles">
    <x-alert />
    ...
</x-layout>
```

Include it in the forms too, so a failed submit shows the list of errors above the fields.

##### Try it

Submit the article form empty.

##### Next step: [Welcome page](https://github.com/jp7io/laravel-apz/wiki/Welcome-page)
