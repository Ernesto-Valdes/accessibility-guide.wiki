## References

[SASS Homepage](http://sass-lang.com/)


## Use Variables

```css
$color-primary:  blue;
$border-radius: 5px;

body {
  background-color: $color-primary;
  border-radius: $border-radius;
}
```


## Mixins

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