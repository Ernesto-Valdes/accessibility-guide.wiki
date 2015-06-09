## References

[SASS Homepage](http://sass-lang.com/)


## Use Variables

Think of variables as a way to store information that you want to reuse throughout your stylesheet. Here's an example:


```css
$color-primary:  blue;
$border-radius: 5px;

box {
  background-color: $color-primary;
  border-radius: $border-radius;
}

button {
  background-color: $color-primary;
  border-radius: $border-radius;
}
```


## Mixins

Some things in CSS are a bit tedious to write, especially with CSS3 and the many vendor prefixes that exist. A mixin lets you make groups of CSS declarations that you want to reuse throughout your site. You can even pass in values to make your mixin more flexible. A good use of a mixin is for vendor prefixes. Here's an example for border-radius.

``` css
@mixin border-radius($radius) {
  -webkit-border-radius: $radius;
     -moz-border-radius: $radius;
      -ms-border-radius: $radius;
          border-radius: $radius;
}

.box { 
  @include border-radius(10px); 
}
```