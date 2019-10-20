The Markup class provides a simple structure for every markup-like element which can be later rendered as string.

## Creating a markup
To make a markup, simply create a new instance of the desired class with 3 possible attributes:
- Tag (required)
- Contents (may be another markup, or a simple string)
- Attributes (provided as associative array)

```
$markup = Markup::create('document', 'Lorem ipsum dolor sit amet.', ['created' => date('Y-m-d')]);
```

## Chainable methods
All methods except `render()` will return the object itself, so may be chained until it is turned into a string.

```
$markup->content('header', Markup::create('title', 'Title of the Lipsum.'))->attr('expires', 'never');
```

## Rendering markups
Just turn the `$markup` instance into string:

```
echo $markup->render();

echo $markup;

var_dump( (string) $markup );
```
