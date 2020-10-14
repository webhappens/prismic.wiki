* **[Defining Documents](#defining-documents)**
* **[Registering Documents](#registering-documents)**
* **[Retrieving Documents](#retrieving-documents)**
  * [Adding Additional Constraints](#adding-additional-constraints)
  * [Chunking Results](#chunking-results)
* **[Retrieving Single Documents](#retrieving-single-documents)**
  * [Single Type Documents](#single-type-documents)

# Defining Documents

Each Custom Type within Prismic may have a corresponding document class in your project. Document classes make it easy for you to query your Prismic repository and organise your code around your content model.

All document classes should extend the base `WebHappens\Prismic\Document` class and define a `protected static $type` property that matches the API ID of the Custom Type in Prismic.

```php
<?php

namespace App;

use WebHappens\Prismic\Document;

class Article extends Document
{
    /**
     * The 'API ID' of the Custom Type in Prismic.
     *
     * @var string
     */
    protected static $type = 'article';
}
```

# Registering Documents

You must register all document classes in a Service Provider using the `Prismic::documents()` method. Typically this would happen in the `register` method of your `App\Providers\AppServiceProvider`.

```php
use App\Article;
use WebHappens\Prismic\Prismic;

public function register()
{
    Prismic::documents([
        Article::class,
    ]);
}
```

# Retrieving Documents

Once you have created a document class and its associated documents in Prismic, you are ready to start retrieving data from your repository. Passing the correct ref (Master, Release, Draft) to the Prismic API is automatically handled for you by the package.

You may retrieve all documents for a Custom Type using the `all` method:

```php
// Retrieve all Article documents
$articles = Article::all();
```

The results will be returned inside a Laravel Collection object.

## Adding Additional Constraints

Each document class is queryable, meaning you may use any of the methods defined in `WebHappens\Prismic\Query` to add additional constraints and return a subset of results:

```php
Article::where('featured', true)
    ->orderBy('title')
    ->get();
```

> You should review all of the methods available in the Querying section of the documentation.

## Chunking Results

If you need to process a lot of Documents, use the `chunk` command. The `chunk` method will retrieve a "chunk" of documents, feeding them to a given Closure for processing. This will conserve memory when working with large result sets:

```php
// Process each Article in chunks of 100
Article::chunk(100, function ($articles) {
    foreach ($articles as $article) {
        //
    }
});
```

Please note that the largest chunk size is 100 due to a limit on the Prismic API.

# Retrieving Single Documents
## Single Type Documents