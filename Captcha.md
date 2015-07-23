## Captcha

##### Add Recaptcha package using composer

```bash
composer require greggilbert/recaptcha
```

##### Add recaptcha provider and facade on the configuration

```bash
nano config/app.php
```

```php
    ...
    'providers' => [
        ...
        Greggilbert\Recaptcha\RecaptchaServiceProvider::class,
    ],
    ...
    'aliases' => [
        ...
        'Recaptcha' => Greggilbert\Recaptcha\Facades\Recaptcha::class,
    ],
```

##### Generate configuration file

```bash
php artisan vendor:publish
```

##### Change recaptcha config to use .env variables and make sure api version is set to 2

```bash
nano config/recaptcha.php
```

```php
...
'public_key'    => env('RECAPTCHA_PUBLIC_KEY'),
'private_key'    => env('RECAPTCHA_PRIVATE_KEY'),
...
'version'       => 2,
...
```

##### Add recaptcha validation on recommend article

```bash
nano app/Http/Requests/RecommendationRequest.php
```

```php
...
    public function rules()
    {
        return [
            'email' => 'required|email',
            'g-recaptcha-response' => 'required|recaptcha'
        ];
    }
...
```

##### Add recaptcha to recommendation view

```bash
nano resources/views/recommendations/create.blade.php
```

```php
...
{!! Form::open(['route' => ['articles.recommendations.store', $article->id]]) !!}
    <div class='form-group'>
        {!! Form::label('email', 'Email:') !!}
        {!! Form::text('email', null, ['class' => 'form-control']) !!}
    </div>
    {!! Recaptcha::render() !!}
    {!! Form::submit('Send Recommendation', ['class' => 'btn btn-primary']) !!}
{!! Form::close() !!}
...
```

##### Add recaptcha keys to environment variables

```bash
nano .env
```

```bash
...
RECAPTCHA_PUBLIC_KEY=YourCaptchaPublicKey
RECAPTCHA_PRIVATE_KEY=YourCaptchaPrivateKey
```

##### Run the server

```bash
php artisan serve
```

##### Run the redis server

```bash
redis-server
```

##### Run queue listen

```bash
php artisan queue:listen
```

##### Recommend a article (Check if this article exists in your database)

```bash
open http://localhost:8000/articles/1/recommendations/create
```

##### Check your e-mail or if you configure to pretend send mail you can check the log

```bash
tail storage/logs/laravel.log
```

##### Add Recaptcha to Git

```bash
git add .
git commit -m "Add recaptcha"
```

##### Next step: [Async External Content](https://github.com/jp7internet/laravel-apz/wiki/Asynchronous-External-Content)
