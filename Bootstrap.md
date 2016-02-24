## Bootstrap

##### Install Node

```bash
brew install node
```

##### Add Bower, move Gulp to dependencies and set cache directories

```bash
nano package.json
```

```js
{
  "private": true,
  "dependencies": {
    "bower": "~1.4.1",
    "gulp": "^3.8.8",
    ...
  },
  "cacheDirectories": ["node_modules", "bower_components"]
}
```

##### Install Node packages (package.json)

```bash
npm install
```

##### Install Bower and Gulp globally to simplify development

```bash
npm install -g bower
npm install -g gulp
```

##### Create Bower file (or bower init)

```bash
nano bower.json
```

```json
{
  "name": "laravel-apz",
  "version": "0.0.0",
  "authors": [
    "JP7 Internet"
  ],
  "moduleType": [
    "amd"
  ],
  "license": "MIT",
  "homepage": "www.jp7.com.br",
  "ignore": [
    "**/.*",
    "node_modules",
    "bower_components",
    "test",
    "tests"
  ]
}
```

##### Add Bootstrap package using bower

```bash
bower install bootstrap-sass --save
```

##### Uncomment Bootstrap line and change to Bower path

```bash
nano resources/assets/sass/app.scss
```

```sass
@import "bower_components/bootstrap-sass/assets/stylesheets/_bootstrap.scss";
```

##### Add node package that gets the main bower files 

```bash
npm install main-bower-files --save
```

##### Add Bower JS using Elixir

```bash
nano gulpfile.js
```

```javascript
var elixir = require('laravel-elixir');
var bowerFiles = require('main-bower-files');

elixir(function(mix) {
    mix.sass('app.scss');
    mix.scripts(bowerFiles('**/*.js'), 'public/js/3rd-party.js', '/');
});
```

##### Compile assets

```bash
gulp
```

##### Create views shared folder

```bash
mkdir resources/views/shared
```

##### Create navbar partial

```bash
nano resources/views/shared/nav.blade.php
```

```php
<nav class="navbar navbar-default">
    <div class="container-fluid">
        <div class="navbar-header">
            <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1">
                <span class="sr-only">Toggle Navigation</span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
            </button>
            <a class="navbar-brand" href="/">Laravel Apz</a>
        </div>

        <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
            <ul class="nav navbar-nav">
                <li>{!! link_to_route('articles.index', 'Articles') !!}</li>
                <li>{!! link_to_route('authors.index', 'Authors') !!}</li>
            </ul>
        </div>
    </div>
</nav>
```

##### Add Bootstrap and navbar to template

```bash
nano resources/views/layouts/html.blade.php
```

```php
<!DOCTYPE html>
<html>
    <head>
        <title>Laravel Apz</title>
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" type="text/css" href="/css/app.css">
    </head>
    <body>
        @include('shared.nav')
        <section id="content" class="container-fluid">
            @yield('content')
        </section>
        <script type="text/javascript" src='/js/3rd-party.js'></script>
    </body>
</html>
```

##### Run the server

```bash
php artisan serve
```

##### Open any page in the browser to check the results

```bash
open http://localhost:8000/articles
```

##### Ignore Bower and Gulp generated files in Git

```bash
echo "/bower_components" >> .gitignore
echo "/public/js/*" >> .gitignore
echo "/public/css/" >> .gitignore
```

##### Add Bootstrap to Git

```bash
git add .
git commit -m "Add Bootstrap"
```

##### Next step: [Bootstrap CRUD](https://github.com/jp7internet/laravel-apz/wiki/Bootstrap-CRUD)
