## References

- [HTML Best Practice](https://github.com/hail2u/html-best-practices)
- [HTML Best Practice for SEO](http://focusdesigner.com/html-best-practices-for-effective-seo/)


> Suspendisse nec nunc vitae lectus malesuada finibus. Vestibulum eget enim et quam sagittis facilisis. Maecenas aliquet porta efficitur. Donec pretium ultricies ex, eu scelerisque nunc commodo ut. Maecenas porttitor facilisis dignissim.

## Page Structure
``` html 
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- Meta Data -->
    <!-- Page Title -->
    <!-- CSS References -->

    <!-- IE8 support of HTML5 elements and media queries -->
    <!--[if lt IE 9]>
    <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
    <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
    <![endif]-->
  </head>
  <body>
    <!-- Main Content -->

    <!-- JS References -->
  </body>
</html>
```

## Page Title - 

Optimal Format - aliquet porta efficitur. Donec pretium ultricies ex, eu scelerisque nunc commodo ut. Maecenas porttitor facilisis dignissim.

``` html 
<title>Primary Keyword - Secondary Keyword | Brand Name</title>
``` 


## Doctype and layout

All documents must be using the HTML5 doctype and the <html> element should have a "lang" attribute. The `<head>` should also at a minimum include "viewport" and "charset" meta tags.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Page Title</title>
    <!-- CSS References -->
  </head>
  <body></body>
  <!-- JS References -->
</html>
```

## Forms

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc est ante, viverra et urna egestas, dictum mollis velit. Sed enim leo, varius id sagittis ac, interdum id lacus. Integer porta ac dui vel tincidunt. In non nibh congue, blandit diam at, rhoncus lacus. Phasellus vestibulum tellus ac massa vestibulum aliquam.


```html
<!-- Code Template -->
<label for="fieldName">email</label>
<input type="text" id="fieldName" name="name" value="" />
```

### Email Field

However, HTML5 defines 13 new field types, and for reasons that will become clear in a moment, there is no reason not to start using them.

```html
<!-- Code Template -->
<label for="fieldEmail">email</label>
<input type="email" id="fieldEmail" name="email" value="" />
```

### URL Field
```html
<!-- Code Template -->
<label for="fieldEmail">email</label>
<input type="email" id="fieldEmail" name="email" value="" />
```


## Targeting Internet Explorer

Suspendisse nec nunc vitae lectus malesuada finibus. Vestibulum eget enim et quam sagittis facilisis. Maecenas aliquet porta efficitur. Donec pretium ultricies ex, eu scelerisque nunc commodo ut. Maecenas porttitor facilisis dignissim.

``` html
<!doctype html>
<!--[if lt 10]><html lang="en" class="ie ie9"><![endif]-->
<!--[if gt IE 10]><!--><html lang="en"> <!--<![endif]-->
```


## Avoid Inline Styles

When you're hard at work on your markup, sometimes it can be tempting to take the easy route and sneak in a bit of styling.

```html 
<p style="color: red;">Avoid inline styles</p>
```

## All Images Require "Alt" Attributes

It's easy to ignore the necessity for alt attributes within image tags. Nevertheless, it's very important, for accessibility and validation reasons, that you take an extra moment to fill these sections in.

```html 
<img src="david-portrait.jpg" alt="David Portrait" />
```

## Another

Fusce vitae malesuada nulla, nec viverra tortor. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Nullam pellentesque in erat interdum venenatis. Vivamus ut dolor sed lacus maximus eleifend. Quisque pharetra, nibh vitae ultricies commodo, neque justo feugiat diam, id viverra elit enim vitae quam.

``` html
<!doctype html>
<!--[if lt 10]><html lang="en" class="ie ie9"><![endif]-->
<!--[if gt IE 10]><!--><html lang="en"> <!--<![endif]-->
```


