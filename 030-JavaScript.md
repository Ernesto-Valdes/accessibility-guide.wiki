## References

- [JS Best Practices](http://www.w3schools.com/js/js_best_practices.asp)
- [Front End Guidelines](https://github.com/bendc/frontend-guidelines)



> Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc est ante, viverra et urna egestas, dictum mollis velit. Sed enim leo, varius id sagittis ac, interdum id lacus. Integer porta ac dui vel tincidunt. In non nibh congue, blandit diam at, rhoncus lacus. Suspendisse nec nunc vitae lectus malesuada finibus. Vestibulum eget enim et quam sagittis facilisis. Maecenas aliquet porta efficitur. Donec pretium ultricies ex, eu scelerisque nunc commodo ut. Maecenas porttitor facilisis dignissim. 


## Variable declarations

One `var` statement must be used per variable assignment. These must be declared at the top of the function in which they are being used.

``` javascript
// GOOD:
var string = 'Hello';
var int = 13;
var obj = {};

// GOOD:
var string = 'string';
var array = [
  'monday', 'tuesday', 'friday'
];

// BAD:
var string = 'Hello';var int = 13;var obj = {};
```


## Naming

All properties, functions and methods must use lowercase camelCase:

``` javascript 
var myUsername = 'bill';
var dataArray = [
  'Monday', 'Tuesday', 'Friday'
];
```

Constants must be uppercase with spaces delimited by underscores:

``` javascript 
var env = {
  PRODUCTION:  'production',
  DEVELOPMENT: 'development',
  TESTING:     'testing'
};
```


## Comments
Comments should be used to explain anything that may be unclear when you return to it in six months time. Single line comments should be used for all inline comments that do not form part of the documentation.

``` javascript
// Export the function to either the exports or global object depending
// on the current environment. This can be either an AMD module, CommonJS
if (typeof module.define === 'function' && module.define.amd) {
  module.define('broadcast', function () {
    return Broadcast;
  });
} else if (module.exports) {
  module.exports = Broadcast;
} else {
  module.Broadcast = Broadcast;
}
```


## You Might Not Need jQuery

### Hide
**jQuery**
```js
$(el).hide();
```

**IE8+**
```js
el.style.display = 'none';
```


### Show
**jQuery**
```js
$(el).show();
```

**IE8+**
```js
el.style.display = '';
```


### Add Class

**jQuery** 
```js 
$(el).addClass(className);
``` 

**IE8+**
```js
if (el.classList)
  el.classList.add(className);
else
  el.className += ' ' + className;
```

### Remove

**jQuery** 
```js 
$(el).remove();
```

**IE8+**

```js 
el.parentNode.removeChild(el);
```

If you want to see [Others](http://youmightnotneedjquery.com/).



**************

This wiki indexes libraries and resources available for JavaScript. In addition it provides some starting points for newbies in form of [[Beginner's Resources]]. In case you want to contribute, do take a look at [[Meta]] first for some extra pointers. Happy hacking!

> IMPORTANT! [jster.net](http://jster.net/) is a spiritual successor of jswiki. There is more content but the site is less of a wiki. jswiki will remain here as more of a communal alternative. In addition you might want to check out the following:

* [jsgamewiki](https://github.com/DaRaFF/jsgamewiki)
* [Microjs](http://microjs.com/)
* [JSDB](http://www.jsdb.io/)
* [JSPkg](http://jspkg.com/)
* [jQuery Plugin Registry](http://plugins.jquery.com/)
* [Unheap](http://www.unheap.com/) - jQuery plugins
* [JavascriptOO](http://www.javascriptoo.com/)
* [The Toolbox](http://thetoolbox.cc/)
* [component.io](http://component.io/)
* [Bower components](http://sindresorhus.com/bower-components/)

The following lists contain main categories of this site (sorted roughly based on page quality):

## Essentials

* [[Application Frameworks]]
* [[Mobile Frameworks]]
* [[MVC Frameworks]]
* [[MVVM Frameworks]]
* [[ServerSide libraries]]
* [[Testing frameworks]]
* [[Templating engines]]
* [[Toolkits]]
* [[Loaders]]

## Multimedia

* [[Game Engines]]
* [[Physics libraries]]
* [[Animation libraries]]
* [[Audio libraries]]
* [[Scene graphs]]

## Graphics

* [[Canvas Wrappers]]
* [[WebGL]]
* [[Image manipulation]]
* [[Visualization libraries]]
* [[SVG libraries]]
* [[Color libraries]]
* [[Mapping libraries]]

## Data

* [[Data structures]]
* [[Date libraries]]
* [[File Formats]]
* [[Storage libraries|Storage-libraries]]
* [[Strings]]

## UI

* [[UI Libraries]]
* [[Keyboard wrappers|Keyboard-wrappers]]
* [[Notifications]]
* [[Presentation libraries|Presentation-libraries]]
* [[Timing]]
* [[Touch]]
* [[Parallax]]

## Utilities

* [[Async / Control Flow / Event|Async---Control-Flow---Event-Libraries]]
* [[Class System]]
* [[DOM]]
* [[Functional programming]]
* [[HTML5 Cross Browser Polyfills|https://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills]]
* [[i18n and l10n]]
* [[Math libraries]]
* [[ECMAScript language tools|http://clausreinke.github.com/js-tools/resources.html]]
* [[Routing]]
* [[Session]]
* [[Selector libraries]]

## Development

* [[Package Managers]]
* [[Build Utilities]]
* [[Code protection|Code-protection]]
* [[Compilers and Parsers|https://github.com/jashkenas/coffee-script/wiki/List-of-languages-that-compile-to-JS]]
* [[Debugging Tools]]
* [[Documentation Tools]]
* [[Live coding Tools]]
* [[Boilerplates]]

## Applications

* [[Html5 Applications]]
* [[Code editors]]
* [[WYSIWYG editors]]