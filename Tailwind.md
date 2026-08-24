## Tailwind

The 5.2 version of this guide installed Bootstrap 3 through Bower, compiled it with Gulp and
Laravel Elixir, and committed a `gulpfile.js`. Bower is deprecated, Elixir was replaced by Mix
and Mix by Vite. A new Laravel already ships Vite and Tailwind, so this step is mostly deleting
the question.

##### What the installer gave you

```bash
cat package.json
```

```json
{
    "$schema": "https://www.schemastore.org/package.json",
    "private": true,
    "type": "module",
    "scripts": {
        "build": "vite build",
        "dev": "vite",
        "e2e:all": "node tests/browser/run-all.mjs",
        "e2e:articles": "node tests/browser/articles.mjs",
        "e2e:authors": "node tests/browser/authors.mjs",
        "e2e:recommendations": "node tests/browser/recommendations.mjs",
        "e2e:sweep": "node tests/browser/sweep.mjs"
    },
    "devDependencies": {
        "@tailwindcss/vite": "^4.0.0",
        "concurrently": "^10.0.3",
        "laravel-vite-plugin": "^3.1",
        "playwright": "^1.61.1",
        "tailwindcss": "^4.0.0",
        "vite": "^8.0.0"
    },
    "optionalDependencies": {
        "@laravel/multiplex": "^0.4.1"
    }
}
```

The `e2e:*` scripts arrive in [Browser Tests](https://github.com/jp7io/laravel-apz/wiki/Browser-Tests).
Everything else is stock.

##### The stylesheet

```bash
cat resources/css/app.css
```

```css
@import "tailwindcss";
```

One line. Tailwind 4 needs no config file and no content globs: it scans the project itself.

##### Configure Vite

```bash
nano vite.config.js
```

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
        tailwindcss(),
    ],
    server: {
        // Pinned and strict. Vite does not fail on a taken port, it increments, and the machine
        // this runs on has four other projects in the 5173-5176 block.
        port: 5177,
        strictPort: true,
        watch: {
            ignored: ['**/storage/framework/views/**'],
        },
    },
});
```

The pinned port is the same lesson as `SERVER_PORT` in [Setup](https://github.com/jp7io/laravel-apz/wiki/Setup),
with a sharper edge. Vite does not fail when its port is taken, it increments, so on a machine
running several projects it silently lands somewhere else and the page loads assets from
another app. `strictPort: true` turns that into a startup error.

##### Load the bundle

`@vite` is already in the layout component from the previous step:

```blade
@vite(['resources/css/app.css', 'resources/js/app.js'])
```

In development it points at the Vite dev server and hot-reloads. In production it reads
`public/build/manifest.json` and emits the hashed filenames. The Blade directive is the same
either way.

##### Run both

```bash
npm run dev
```

In another terminal:

```bash
php artisan serve
```

Or both at once, with a queue worker and a log tail:

```bash
composer dev
```

##### Next step: [Tailwind CRUD](https://github.com/jp7io/laravel-apz/wiki/Tailwind-CRUD)
