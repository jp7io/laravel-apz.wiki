## Send Email

##### Generate the mailable

```bash
php artisan make:mail ArticleRecommendation --markdown=emails.article
```

Laravel 5.2 sent mail with `Mail::send('emails.article', $data, function ($message) { ... })`,
a closure configuring the message. Mailables replaced that: the class is the message, so it can
be constructed, queued, rendered and asserted on in a test.

##### Write it

```bash
nano app/Mail/ArticleRecommendation.php
```

```php
<?php

namespace App\Mail;

use App\Models\Article;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Mail\Mailables\Envelope;
use Illuminate\Queue\SerializesModels;

class ArticleRecommendation extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    public function __construct(public Article $article) {}

    public function envelope(): Envelope
    {
        return new Envelope(subject: 'Recommendation');
    }

    public function content(): Content
    {
        return new Content(markdown: 'emails.article');
    }
}
```

`implements ShouldQueue` is the whole of "send this in the background". See
[Jobs Queue](https://github.com/jp7io/laravel-apz/wiki/Jobs-Queue).

`SerializesModels` means the `Article` travels through the queue as its id and is looked up
again when the job runs, instead of being serialized whole and going stale.

##### The controller

```bash
nano app/Http/Controllers/RecommendationsController.php
```

```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\RecommendationRequest;
use App\Mail\ArticleRecommendation;
use App\Models\Article;
use Illuminate\Contracts\View\View;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Mail;

class RecommendationsController extends Controller
{
    public function create(Article $article): View
    {
        return view('recommendations.create', compact('article'));
    }

    public function store(RecommendationRequest $request, Article $article): JsonResponse|RedirectResponse
    {
        Mail::to($request->string('email')->value())->queue(new ArticleRecommendation($article));
        session()->flash('flash_message', 'Your recommendation was sent');

        if ($request->wantsJson()) {
            return response()->json(['message' => 'Your recommendation was sent']);
        }

        return to_route('articles.index');
    }
}
```

##### The form request

```bash
php artisan make:request RecommendationRequest
nano app/Http/Requests/RecommendationRequest.php
```

```php
<?php

namespace App\Http\Requests;

use App\Rules\Recaptcha;
use Illuminate\Foundation\Http\FormRequest;

class RecommendationRequest extends FormRequest
{
    /** @return array<string, mixed> */
    public function rules(): array
    {
        return [
            'email' => ['required', 'email:filter'],
            'g-recaptcha-response' => [new Recaptcha],
        ];
    }
}
```

##### Point the mailer somewhere safe

```bash
nano .env
```

```
MAIL_MAILER=log
```

Mail is written to `storage/logs/laravel.log` instead of being sent. Nothing leaves the machine
while you are building.

##### Next step: [Send Email Views](https://github.com/jp7io/laravel-apz/wiki/Send-Email-Views)
