## Ajax CRUD

Creating an article opens the form in a modal, submits it without leaving the page, and swaps
the refreshed list back in. The 5.2 version did this with jQuery and jquery-ujs, driven by
`data-remote` attributes. Both are unmaintained, and neither is needed: `fetch` and the native
`<dialog>` element cover it in about seventy lines with no dependency at all.

##### The dialog

```bash
nano resources/views/components/modal.blade.php
```

```blade
{{-- m-auto is what centres it: Tailwind's preflight zeroes the margin the UA stylesheet uses. --}}
<dialog id="modal" class="m-auto w-full max-w-xl rounded-xl border border-slate-200 p-0 backdrop:bg-slate-900/40">
    <button
        type="button"
        data-close-modal
        aria-label="Close"
        class="absolute end-3 top-3 rounded-lg px-2 py-1 text-xl leading-none text-slate-400 hover:bg-slate-100 hover:text-slate-700"
    >&times;</button>

    <div id="modal-body" class="p-6"></div>
</dialog>
```

`<dialog>` gives you the backdrop, the top layer, Escape-to-close and focus trapping for free.

The `m-auto` is load-bearing and cost an afternoon to find. A modal `<dialog>` is centred by
the browser's own `margin: auto`, and Tailwind's preflight resets `margin: 0` on everything.
Without the class the dialog opens in the top-left corner.

##### The script

```bash
nano resources/js/remote-forms.js
```

```js
/**
 * Opens `a[data-remote]` in the modal and submits the form it contains without leaving the page.
 *
 * The server serves the same routes either way: an `X-Requested-With` request renders the bare
 * fragment, so nothing here needs a dedicated endpoint.
 */
const AJAX = { 'X-Requested-With': 'XMLHttpRequest' };

const modal = document.getElementById('modal');
const modalBody = document.getElementById('modal-body');
const pageContent = document.getElementById('page-content');

document.addEventListener('click', async (event) => {
    if (event.target.closest('[data-close-modal]')) {
        modal.close();

        return;
    }

    const link = event.target.closest('a[data-remote]');

    if (!link || event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey) {
        return;
    }

    event.preventDefault();

    const response = await fetch(link.href, { headers: AJAX });

    modalBody.innerHTML = await response.text();
    modal.showModal();
});

// Clicking the backdrop lands on the dialog itself, never on anything inside it.
modal.addEventListener('click', (event) => {
    if (event.target === modal) {
        modal.close();
    }
});

document.addEventListener('submit', async (event) => {
    const form = event.target;

    if (!modal.contains(form)) {
        return;
    }

    event.preventDefault();

    const response = await fetch(form.action, {
        method: 'POST',
        body: new FormData(form),
        headers: { ...AJAX, Accept: 'application/json' },
    });

    if (response.status === 422) {
        showErrors(form, Object.values((await response.json()).errors).flat());

        return;
    }

    modal.close();
    pageContent.innerHTML = await (await fetch(window.location.href, { headers: AJAX })).text();
});

function showErrors(form, messages) {
    const box = form.querySelector('#alert-box');

    box.querySelector('ul').replaceChildren(...messages.map((message) => {
        const item = document.createElement('li');
        item.textContent = message;

        return item;
    }));

    box.classList.remove('hidden');
}
```

```bash
nano resources/js/app.js
```

```js
import './remote-forms';
```

How it hangs together:

* A click on `a[data-remote]` fetches that URL with `X-Requested-With`, which makes the layout
  component render the bare fragment. The fragment goes into the dialog.
* A submit inside the dialog is sent with `Accept: application/json`, so a validation failure
  comes back as 422 with a JSON body and the controller's `wantsJson()` branch returns the
  model on success. Nothing server-side knows about the modal.
* On success the script re-fetches the current URL as a fragment and swaps `#page-content`.
  The flash message set during the POST is rendered by that GET.

The modifier and button checks on the click handler keep ⌘-click and middle-click opening a
real tab, which is the sort of thing a `data-remote` library did for you and a hand-rolled
handler has to remember.

##### Mark the trigger

```bash
nano resources/views/articles/index.blade.php
```

```blade
<x-button href="{{ route('articles.create') }}" data-remote>New Article</x-button>
```

Only this one link is marked. Editing stays a full page load, as it was in 5.2.

##### Watch out for the id

The layout's region is `id="page-content"`, not `id="content"`, because the article form has a
`content` field and therefore an `<textarea id="content">`. Two elements sharing an id is
invalid HTML, and `document.getElementById` silently picks one of them. Field ids come from
field names, which use underscores, so a hyphenated id cannot collide with one.

##### Try it

```bash
npm run build
open http://localhost:8011/articles
```

Click New Article. Submit it empty, and the errors appear inside the modal. Fill it in, and the
list refreshes underneath without a page load.

##### Next step: [Send Email](https://github.com/jp7io/laravel-apz/wiki/Send-Email)
