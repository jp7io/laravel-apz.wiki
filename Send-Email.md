## Send Email

##### Create article mailer

```bash
mkdir app/Mailers
nano app/Mailers/ArticleMailer.php
```

```php
<?php

namespace App\Mailers;

use Mail;
use App\Article;

class ArticleMailer
{
    public function recommendTo($email, Article $article)
    {
        Mail::send('emails.article', ['article' => $article], function ($message) use ($email) {
            $message->to($email)->subject('Recommendation');
        });
    }
}
```

##### Create article mailer recommendation view

```bash
mkdir resources/views/emails
nano resources/views/emails/article.blade.php
```

```php
<p>Dear friend,</p>
<p>
    Check this great article:
    {!! link_to_route('articles.show', $article['title'], $article['id']) !!}
</p>
```

##### Autoload mailers with composer

```bash
nano composer.json
```

```yml
    ...
    "classmap": [
        ...
        "app/Mailers"
    ],
    ...
```

##### Change configurations default e-mail from environment

```bash
nano config/mail.php
```

```php
    ...
    'from' => [
        'address' => env('MAIL_ADDRESS'),
        'name' => env('MAIL_NAME')
    ],
    ...
```

##### Add option to configure mail pretend through env

```bash
nano config/mail.php
```

```php
    ...
    'pretend' => env('MAIL_PRETEND', false),
    ...
```

##### Add environment variables (you can set to pretend send e-mails due test reasons)

```bash
nano .env
```

```bash
...
MAIL_DRIVER=smtp
MAIL_HOST=smtp.yourmail.com
MAIL_PORT=587
MAIL_USERNAME=youruser
MAIL_PASSWORD=yourpassword
MAIL_ENCRYPTION=null
MAIL_ADDRESS=youruser@yourmail.com
MAIL_NAME=Your Name
MAIL_PRETEND=true
```

##### Send recommendation using console

```bash
php artisan tinker
```

```bash
$mailer = new \App\Mailers\ArticleMailer
$mailer->recommendTo('me@domain.local', \App\Article::first());
```

##### Create recommendation request

```bash
php artisan make:request RecommendationRequest
```

##### Add validation

```
nano app/Http/Requests/RecommendationRequest.php
```

```php
    ...
    public function authorize()
    {
        return true;
    }

    public function rules()
    {
        return [
            'email' => 'required|email'
        ];
    }
    ...
```

##### Create recommendation controller

```bash
php artisan make:controller RecommendationsController --plain
```

##### Add method to "store" recommendation

```bash
nano app/Http/Controllers/RecommendationsController.php
```

```php
<?php

namespace App\Http\Controllers;

use Request;
use App\Http\Requests\RecommendationRequest;
use App\Http\Controllers\Controller;
use App\Article;
use App\Mailers\ArticleMailer;

class RecommendationsController extends Controller
{
    public function store(RecommendationRequest $request, Article $article, ArticleMailer $mailer)
    {
        $mailer->recommendTo($request->input('email'), $article);

        return ['Your recommendation was sent.'];
    }
}

```

##### Create recommendations routes

```bash
nano app/Http/routes.php
```

```php
...
Route::resource('articles.recommendations', 'RecommendationsController', ['only' => ['create', 'store']]);
```

##### Restart the server

```bash
php artisan serve
```

##### Send recommendation using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:8000/articles/1/recommendations \
     --data "email=user@domain.local"
```

```bash
["Your recommendation was sent."]
```

##### Check your mailbox or laravel.log

```bash
tail storage/logs/laravel.log
```

##### Add mailer to Git

```bash
git add .
git commit -m "Add mailer to recommend article"
```
