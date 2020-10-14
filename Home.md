* **[Defining Documents](#defining-documents)**
* **[Registering Documents](#registering-documents)**
* **[Retrieving Documents](#retrieving-documents)**
  * [Adding Additional Constraints](#adding-additional-constraints)
  * [Chunking Results](#chunking-results)
* **[Retrieving Single Documents](#retrieving-single-documents)**
  * [Single Type Documents](#single-type-documents)

# Defining Documents

Each Custom Type within Prismic may have a corresponding document class in your project. Document classes make it easy for you to query your Prismic repository and organise your code around your content model.

All document classes should extend the base `WebHappens\Prismic\Document` class and define a `protected static $type` property which matches the API ID of the Custom Type in Prismic.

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

# Retrieving Documents
## Adding Additional Constraints
## Chunking Results

# Retrieving Single Documents
## Single Type Documents