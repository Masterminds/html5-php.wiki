When end users of a website or web application submit markup and that markup is going to be displayed back it needs to be sanitized. For example, it's usually not appropriate to display a script tag as that could leave to script injection security issues.

html5-php is not an appropriate tool to use for this form of filtering. Neither is the PHP DOMDocument system provided by libxml.

If you need this form of filtering please look into tools such as [HTML Purifier](http://htmlpurifier.org/) which can be [installed via composer from Packagist](https://packagist.org/packages/ezyang/htmlpurifier).