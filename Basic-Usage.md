The typical use of html5-php is to parse html5 to a DOM or to turn a DOM into html5.

## Parsing
The three ways to easily parse html5 are html5 strings, html5 files, and html5 fragments.

### Parsing html5 strings
```
// An example HTML document:
$html = <<< 'HERE'
  <html>
  <head>
    <title>TEST</title>
  </head>
  <body id='foo'>
    <h1>Hello World</h1>
    <p>This is a test of the HTML5 parser.</p>
  </body>
  </html>
HERE;

// Parse the document. $dom is a DOMDocument.
$dom = \HTML5::loadHTML($html);
```
[`DOMDocument`](http://www.php.net/manual/en/class.domdocument.php) is the same object returned when parsing html4, xml, and xhtml with the built in tools from libxml.

### Parsing html5 files
Parsing a file or resource can happen without loading the markup to a string.
```
// Parse the document. $dom is a DOMDocument.
$dom = \HTML5::loadHTMLFile('path/to/file.html');
```

### Parsing html5 fragments
```
// An example HTML fragment:
$fragment = "<p>This is a test of the HTML5 parser.</p>";

// Parse the document. $dom is a DOMDocumentFragment.
$dom = \HTML5::loadHTMLFragment($fragment);
```
[`DOMDocumentFragment`](http://www.php.net/manual/en/class.domdocumentfragment.php) is similar to `DOMDocument` in that it is a container for elements. DOMDocumentFragments can be attached to DOMDocuments. When that happens all the children are moved to the DOMDocument.

## Serializing (Writing)
The serializer can write DOMDocuments and DOMDocumentFragments to strings and files.

## Writing to a string
```
// $dom is either a DOMDocument, DOMDocumentFragment, or DOMNodeList.
$string = \HTML5::saveHTML($dom);
```

### Writing to a file
```
// $dom is either a DOMDocument, DOMDocumentFragment, or DOMNodeList.
$string = \HTML5::save($dom, 'path/to/file.html');
```

### Options
There are default and call time options for the serializer. Default options can be retrieved using `\HTML5::options()` and set with `\HTML5::setOption($name, $value)`.

#### Entity Encoding
html5 has a [long list of entities to encode](http://www.w3.org/TR/html5/syntax.html#named-character-references) going beyond the typical use cases. These include characters like periods, commas, and thousands of other common characters. There is an option of whether to encode the entire list or whether to encode only the basics as done by [`htmlspecialchars`](http://www.php.net/manual/en/function.htmlspecialchars.php). The default is only the basic characters.

To change the default value to encode all entities:
```
\HTML5::setOption('encode_entities', TRUE);
```

To encode all entities at call time:
```
// $dom is either a DOMDocument, DOMDocumentFragment, or DOMNodeList.
$string = \HTML5::saveHTML($dom, array('encode_entities' => TRUE));
```

#### Output Rules
The serializer (writer) has a rule set for writing elements. This is a configurable option and a class used needs to implement `\HTML5\Serializer\RulesInterface`. The default implementation is `\HTML5\Serializer\OutputRules` which writes out the DOM as is.

Why would you want an alternative? html5 can have varied markup. For example, an output could generate minified html5 missing some closing tags and so forth.

To change the default rule implementation:
```
\HTML5::setOption('output_rules', '\Namespace\Class');
```

To specify it at call time:
```
// $dom is either a DOMDocument, DOMDocumentFragment, or DOMNodeList.
$string = \HTML5::saveHTML($dom, array('output_rules' => '\Namespace\Class'));
```