## Browser Tests

Some of this app cannot be tested by any HTTP test. The create form arrives in a modal over
`fetch`, the refreshed list is swapped into the page by JavaScript, and both depend on a bundle
Vite has to have built. A broken build is a 200 whose page does nothing when clicked, and no
feature test can tell the difference.

The 5.2 version used Codeception's WebDriver suite against a Selenium server. This uses
Playwright directly, driven by plain node scripts: no runner, no config file, no Java.

##### Install it

```bash
npm install --save-dev playwright
npx playwright install chromium
```

Chromium is a separate download because `.npmrc` sets `ignore-scripts=true`, so npm will not
run the package's postinstall for you.

##### The shared plumbing

```bash
mkdir -p tests/browser
nano tests/browser/_e2e.mjs
```

```js
/**
 * Shared plumbing for the browser tests that drive the real app.
 *
 * Everything here needs the app running (E2E_BASE, default localhost:8011) and a database these
 * scripts are allowed to empty, because each of them starts from `db:truncate`.
 */
import { execFileSync } from 'node:child_process';

export const BASE = process.env.E2E_BASE ?? 'http://localhost:8011';

const ROOT = new URL('../..', import.meta.url).pathname;

/** App URL: url('articles') -> http://localhost:8011/articles */
export const url = (path = '') => `${BASE}/${path.replace(/^\//, '')}`;

/**
 * Run PHP against a booted app and return ONLY what the snippet echoed.
 *
 * Fenced, because a warning or a query log printed by the framework lands on the same stdout and
 * scraping the tail of it picks up whichever line came last.
 *
 * Piped to php's stdin rather than passed as `php -r`: snippets carry $variables and quotes the
 * shell would expand.
 */
export function php(code) {
  const out = execFileSync('php', {
    cwd: ROOT,
    encoding: 'utf8',
    input: `<?php
      require 'vendor/autoload.php';
      $app = require 'bootstrap/app.php';
      $app->make(Illuminate\\Contracts\\Console\\Kernel::class)->bootstrap();
      echo "\\n<<<E2E:";
      ${code}
      echo ":E2E>>>\\n";`,
  });

  const fenced = out.match(/<<<E2E:([\s\S]*?):E2E>>>/);

  if (!fenced) throw new Error(`php(): no fenced output.\n${out.slice(-800)}`);

  return fenced[1].trim();
}

export const phpJson = (code) => JSON.parse(php(code));

export const artisan = (...args) =>
  execFileSync('php', ['artisan', ...args], { cwd: ROOT, encoding: 'utf8' });

/**
 * Refuse to run against anything but a throwaway database.
 *
 * Every script here truncates before it starts and cannot roll that back: the writes happen in
 * the app's own process, not in this one. The check is the app's environment rather than a list
 * of database names, so an unknown setup fails closed.
 */
export function requireDisposableDatabase() {
  const environment = php("echo app()->environment();");

  if (!['local', 'testing'].includes(environment)) {
    console.error(
      `Refusing to run against APP_ENV=${environment}: these scripts truncate every table.\n` +
      `Point E2E_BASE at a local app, or run them against .env.example's sqlite database.`
    );
    process.exit(2);
  }

  artisan('db:truncate');
}

/** An author with the articles a script needs, returned with the ids it will drive. */
export function seedAuthor({ articles = 0 } = {}) {
  return phpJson(`
    $author = App\\Models\\Author::factory()->create(['name' => 'Author1']);
    $articles = App\\Models\\Article::factory(${articles})->create(['author_id' => $author->id]);
    echo json_encode(['id' => $author->id, 'name' => $author->name, 'email' => $author->email,
                      'articles' => $articles->map->only('id', 'title')->all()]);
  `);
}

/**
 * Wait for a locator and answer whether it turned up, rather than throwing.
 *
 * A bare `waitFor` kills the script on timeout, so the tally never prints and the checks after it
 * never run: one slow fetch reads as a crash instead of as one failed expectation.
 */
export async function appears(locator, { state = 'visible', timeout = 5000 } = {}) {
  try {
    await locator.waitFor({ state, timeout });

    return true;
  } catch {
    return false;
  }
}

export function reporter() {
  const results = [];

  const check = (name, ok, detail = '') => {
    results.push({ name, ok: !!ok });
    console.log(`  ${ok ? 'PASS' : 'FAIL'}  ${name}${detail ? `  -- ${detail}` : ''}`);

    return !!ok;
  };

  /** Print the tally and set the exit code, so a script ending on a bare report() still fails. */
  const report = (label = '') => {
    const failed = results.filter((result) => !result.ok);

    console.log(`\n${results.length - failed.length}/${results.length} checks passed${label ? `  (${label})` : ''}`);
    process.exitCode = failed.length ? 1 : 0;

    return failed.length;
  };

  return { check, report };
}
```

What each piece is for:

* `php()` runs a snippet against a booted application, which is how a script sets up fixtures
  and asserts on things the browser cannot see, such as what is on the queue. The output is
  fenced because framework warnings land on the same stdout.
* `requireDisposableDatabase()` refuses to run outside `local` or `testing`. Every script here
  truncates before it starts and cannot roll that back: the writes happen in the application's
  process, not the script's.
* `appears()` is a `waitFor` that answers instead of throwing. A bare `waitFor` kills the
  script on timeout, so the tally never prints and every check after it is skipped, turning one
  slow fetch into what looks like a crash.
* `reporter()` gives `check(name, ok, detail)` and a `report()` that sets the exit code.

##### The truncate command

```bash
php artisan make:command DbTruncate
nano app/Console/Commands/DbTruncate.php
```

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\Str;

class DbTruncate extends Command
{
    protected $signature = 'db:truncate';

    protected $description = 'Empty every table but migrations. Local and testing only';

    /** SQLite keeps its autoincrement counters in a table truncate cannot touch. */
    private const SKIP = ['migrations', 'sqlite_sequence'];

    public function handle(): int
    {
        if (! $this->laravel->environment(['local', 'testing'])) {
            $this->error('Refusing to truncate outside local and testing.');

            return self::FAILURE;
        }

        $tables = collect(Schema::getTableListing())
            ->map(fn (string $table): string => Str::afterLast($table, '.'))
            ->reject(fn (string $table): bool => in_array($table, self::SKIP, true));

        Schema::withoutForeignKeyConstraints(function () use ($tables): void {
            $tables->each(fn (string $table) => DB::table($table)->truncate());
        });

        $this->info("Truncated {$tables->count()} tables.");

        return self::SUCCESS;
    }
}
```

`Schema::getTableListing()` is native since Laravel 11. The 5.2 version needed
`doctrine/dbal` and `DB::connection()->getDoctrineSchemaManager()->listTableNames()`.

##### A whole-site sweep

```bash
nano tests/browser/sweep.mjs
```

```js
// Walks every screen the app serves, looking for the failures a status code cannot see: a page
// that renders 200 with a console error, a missing bundle, or chrome that did not come out.
//
// This is the gate that answers "is the whole site up", as opposed to the flow scripts, which
// each prove one journey works.
//
// Read-only, but it seeds fixtures, so it truncates first like the others.
import { chromium } from 'playwright';
import { appears, requireDisposableDatabase, reporter, seedAuthor, url } from './_e2e.mjs';

requireDisposableDatabase();

const { check, report } = reporter();
const author = seedAuthor({ articles: 1 });
const article = author.articles[0];

const SCREENS = [
    { path: '/', heading: 'Laravel Apz' },
    { path: 'articles', heading: 'Articles' },
    { path: 'articles/create', heading: 'New Article' },
    { path: `articles/${article.id}`, heading: article.title },
    { path: `articles/${article.id}/edit`, heading: 'Edit Article' },
    { path: `articles/${article.id}/recommendations/create`, heading: 'Recommend' },
    { path: 'authors', heading: 'Authors' },
    { path: 'authors/create', heading: 'New Author' },
    { path: `authors/${author.id}`, heading: author.name },
    { path: `authors/${author.id}/edit`, heading: 'Edit Author' },
];

const JSON_ENDPOINTS = [
    { path: 'articles', holds: article.title },
    { path: `articles/${article.id}`, holds: article.title },
    { path: 'authors', holds: author.name },
    { path: `authors/${author.id}`, holds: author.email },
];

const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });

let consoleErrors = [];
let jsErrors = [];

page.on('console', (message) => message.type() === 'error' && consoleErrors.push(message.text()));
page.on('pageerror', (error) => jsErrors.push(error.message));

try {
    for (const screen of SCREENS) {
        consoleErrors = [];
        jsErrors = [];

        const response = await page.goto(url(screen.path));

        check(`${screen.path} answers 200`, response.status() === 200, String(response.status()));
        check(`${screen.path} renders its heading`, await appears(page.getByRole('heading', { name: new RegExp(screen.heading, 'i') }).first()));
        check(`${screen.path} keeps the navbar`, await page.getByRole('link', { name: 'Laravel Apz' }).count() === 1);
        check(`${screen.path} has no console errors`, consoleErrors.length === 0, consoleErrors.join(' | '));
        check(`${screen.path} has no javascript errors`, jsErrors.length === 0, jsErrors.join(' | '));
    }

    // The bundle, which every screen above links and none of them proves arrived: a stale or
    // missing manifest is a 200 whose page simply does nothing when clicked.
    //
    // Asserted through COMPUTED STYLE rather than the asset URL. The app serves /build/assets/…
    // from the manifest and http://…:5177/… when the vite dev server is up, so a check pinned to
    // either path fails against a perfectly healthy app running the other way.
    const assets = await page.evaluate(() => {
        const background = getComputedStyle(document.body).backgroundColor;

        return {
            background,
            styled: !['rgba(0, 0, 0, 0)', 'rgb(255, 255, 255)', 'transparent'].includes(background),
            modal: typeof document.getElementById('modal')?.showModal === 'function',
            centred: getComputedStyle(document.getElementById('modal')).marginTop === 'auto',
        };
    });

    check('the stylesheet loaded and applied', assets.styled, assets.background);
    check('the dialog is a real dialog', assets.modal);
    check('and Tailwind did not zero the margin that centres it', assets.centred);

    for (const endpoint of JSON_ENDPOINTS) {
        const response = await page.request.get(url(endpoint.path), { headers: { Accept: 'application/json' } });
        const body = await response.text();

        check(`${endpoint.path} serves json`, response.headers()['content-type']?.includes('json'), response.headers()['content-type']);
        check(`${endpoint.path} json holds the record`, body.includes(endpoint.holds));
    }

    const missing = await page.request.get(url('nope'));

    check('an unknown path is a 404', missing.status() === 404, String(missing.status()));
} catch (error) {
    check('the script ran to the end', false, error.message.split('\n')[0]);
} finally {
    await browser.close();
}

process.exit(report());
```

This is the script that answers "is the site up". It is worth reading the stylesheet check: it
asserts a computed style rather than an asset URL, because the app serves `/build/assets/…` from
the manifest and `http://…:5177/…` when the Vite dev server is running, and a check pinned to
either path fails against a perfectly healthy app running the other way.

##### One script per journey

```bash
nano tests/browser/articles.mjs
```

```js
// The articles CRUD, and the half of it a PHP test cannot see: "New Article" opens the create
// form in a modal, submits it over fetch, and swaps the refreshed list back into the page. That
// path is server-rendered markup PLUS the bundle, so a broken build renders as a 200 that does
// nothing when clicked.
//
// Mutating: it truncates before it starts.
import { chromium } from 'playwright';
import { appears, requireDisposableDatabase, reporter, seedAuthor, url } from './_e2e.mjs';

requireDisposableDatabase();

const { check, report } = reporter();
const author = seedAuthor();

const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: 1280, height: 900 } });

const jsErrors = [];
page.on('pageerror', (error) => jsErrors.push(error.message));

try {
    await page.goto(url('articles'));

    check('the list renders', await page.locator('h1', { hasText: 'Articles' }).count() === 1);
    check('it says there is nothing yet', await page.getByText('No articles yet.').count() === 1);

    // Creating: the modal path.
    await page.getByRole('link', { name: 'New Article' }).click();

    check('the create form arrives in the modal', await appears(page.locator('#modal #articles-form')));
    check('the dialog is open', await page.locator('#modal[open]').count() === 1);
    check('the author dropdown is populated', await page.locator('#modal #author_id option').count() === 1);

    await page.locator('#modal [data-close-modal]').click();

    check('the close button dismisses it', await appears(page.locator('#modal'), { state: 'hidden' }));

    await page.getByRole('link', { name: 'New Article' }).click();

    check('and it reopens', await appears(page.locator('#modal #articles-form')));

    await page.fill('#modal #title', '12');
    await page.locator('#modal #articles-form button[type=submit]').click();

    const modalErrors = page.locator('#modal #alert-box');

    check('an invalid article comes back with its errors', await appears(modalErrors));
    check('and the modal stayed open', await page.locator('#modal[open]').count() === 1);
    check('both failures are listed', await modalErrors.locator('li').count() === 2, await modalErrors.innerText());
    check('the title rule is one of them', (await modalErrors.innerText()).includes('title'));

    await page.fill('#modal #title', 'Article Title');
    await page.fill('#modal #content', 'The new text!');
    await page.locator('#modal #articles-form button[type=submit]').click();

    const flash = page.locator('#page-content #flash-message');

    check('a valid article closes the modal and refreshes the list', await appears(flash));
    check('the modal closed', await page.locator('#modal[open]').count() === 0);
    check('the article is on the list', await page.getByRole('link', { name: 'Article Title' }).count() === 1);
    check('with its author', await page.getByText(author.name).count() >= 1);
    check('the flash says what happened', (await flash.innerText()).includes('Article was stored with success'));
    check('the page never reloaded', page.url() === url('articles'));

    // Editing: a plain page, no modal.
    await page.getByRole('link', { name: 'Edit' }).click();

    check('the edit form opens as a page', await appears(page.locator('#articles-form')));
    check('it is prefilled', await page.inputValue('#title') === 'Article Title');

    await page.fill('#content', '');
    await page.locator('#articles-form button[type=submit]').click();

    const pageErrors = page.locator('#page-content #alert-box');

    check('an invalid edit comes back with its errors', await appears(pageErrors));
    check('the content rule is one of them', (await pageErrors.innerText()).includes('content'));
    check('the title typed in survived', await page.inputValue('#title') === 'Article Title');

    await page.fill('#title', 'A better title');
    await page.fill('#content', 'The updated text!');
    await page.locator('#articles-form button[type=submit]').click();
    await page.waitForURL(url('articles'), { timeout: 5000 });

    check('a valid edit lands back on the list', await page.getByRole('link', { name: 'A better title' }).count() === 1);
    check('the flash says what happened', (await flash.innerText()).includes('Article was updated with success'));

    // Reading, then deleting.
    await page.getByRole('link', { name: 'A better title' }).click();

    check('the article reads back', await appears(page.getByText('The updated text!')));

    await page.goto(url('articles'));
    await page.getByRole('button', { name: 'Delete' }).click();
    await page.waitForURL(url('articles'), { timeout: 5000 });

    check('the article is gone', await page.getByText('No articles yet.').count() === 1);
    check('no javascript errors', jsErrors.length === 0, jsErrors.join(' | '));
} catch (error) {
    check('the script ran to the end', false, error.message.split('\n')[0]);
} finally {
    await browser.close();
}

process.exit(report());
```

`authors.mjs` and `recommendations.mjs` follow the same shape and are in the repository.

The `debug@debug` in the authors script is not a typo. The field is `type="email"`, so the
browser refuses to submit anything without an `@` and the server never sees it, while the point
of the check is that the *server* is the authority. `debug@debug` is the value Chrome accepts
and `email:filter` rejects.

##### The runner

```bash
nano tests/browser/run-all.mjs
```

```js
/**
 * Runs every browser script, one at a time.
 *
 * Serially on purpose: each of them truncates the database before it starts, so two at once empty
 * each other's fixtures halfway through. There are four of them and the whole set is seconds.
 *
 *   npm run e2e:all
 *
 * It boots `php artisan serve` itself unless E2E_BASE names a server that is already up.
 */
import { spawn, spawnSync } from 'node:child_process';
import { dirname, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

const ROOT = resolve(dirname(fileURLToPath(import.meta.url)), '../..');
const SCRIPTS = ['sweep', 'articles', 'authors', 'recommendations'];
const BASE = process.env.E2E_BASE ?? 'http://localhost:8011';

/**
 * Whether THIS app answers on BASE, not merely whether something does.
 *
 * `/up` is Laravel's health route, and a neighbour holding the port answers it with a 404 -- which
 * a bare "did the fetch resolve" check reads as success and then drives the wrong application.
 */
const reachable = async () => {
    try {
        return (await fetch(`${BASE}/up`, { signal: AbortSignal.timeout(1000) })).ok;
    } catch {
        return false;
    }
};

let server;

if (await reachable()) {
    console.log(`Using the app already answering on ${BASE}\n`);
} else {
    const port = new URL(BASE).port || '8000';
    console.log(`Nothing on ${BASE}, starting php artisan serve --port=${port}\n`);
    server = spawn('php', ['artisan', 'serve', `--port=${port}`], { cwd: ROOT, stdio: 'ignore' });

    for (let attempt = 0; attempt < 50 && !(await reachable()); attempt++) {
        await new Promise((resume) => setTimeout(resume, 200));
    }

    if (!(await reachable())) {
        server.kill();
        console.error(`Could not start the app on ${BASE}.`);
        process.exit(2);
    }
}

const failed = [];

for (const script of SCRIPTS) {
    console.log(`\n=== ${script} ===`);

    const run = spawnSync('node', [`tests/browser/${script}.mjs`], {
        cwd: ROOT,
        stdio: 'inherit',
        env: { ...process.env, E2E_BASE: BASE },
    });

    if (run.status !== 0) failed.push(script);
}

server?.kill();

console.log(`\n${SCRIPTS.length - failed.length}/${SCRIPTS.length} scripts passed`);

if (failed.length) console.log(`failed: ${failed.join(', ')}`);

process.exit(failed.length ? 1 : 0);
```

Serial on purpose: each script truncates, so two at once empty each other's fixtures.

The reachability check is the other lesson. It asserts `/up` answers 200, not merely that
something answered, because a neighbouring project holding the port replies 404 and a bare
"did the fetch resolve" check reads that as success and then drives the wrong application.

##### Wire up the scripts

```bash
nano package.json
```

```json
    "scripts": {
        "e2e:all": "node tests/browser/run-all.mjs",
        "e2e:sweep": "node tests/browser/sweep.mjs",
        "e2e:articles": "node tests/browser/articles.mjs",
        "e2e:authors": "node tests/browser/authors.mjs",
        "e2e:recommendations": "node tests/browser/recommendations.mjs"
    }
```

##### Run them

```bash
npm run build
npm run e2e:all
```

`run-all` starts `php artisan serve` itself if nothing is answering.

```
=== sweep ===
  PASS  / answers 200
  ...
62/62 checks passed
...
4/4 scripts passed
```

##### Next step: [Continuous Integration](https://github.com/jp7io/laravel-apz/wiki/Continuous-Integration)
