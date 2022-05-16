The html5 parser/serializer is [PSR-0](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md) compliant and should work with any PSR-0 autoloader.

## Composer
The recommended installation approach is through [composer](http://getcomposer.org/). To install, add `masterminds/html5` to your `composer.json` file:

```json
{
  "require" : {
    "masterminds/html5": "dev-master"
  }
}
```

(You may substitute `dev-master` for a more stable release tag, of
course.)

From there, use the `composer install` or `composer update` commands to
install.

## Download
If you need a package download for your own autoloader you can get it from the [release listing](https://github.com/Masterminds/html5-php/releases).

## Autoloading
If you load the library in a manner other other composer you'll need to use a PSR-0 compliant autoloader. Some autoloaders to consider using include:

* [Symfony ClassLoader](https://github.com/symfony/ClassLoader)
* [PSR-0 example loader](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md#example-implementation)

You can visit [a list of additional loaders](https://packagist.org/search/?q=autoloader).