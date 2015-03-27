To create a separate Glyphicons style sheet, create the file `glyphicons.scss` with the following in it:

```scss
@import "_vars", "_media", "../../xm/css/sass/_xm_mixins", "../../xm/css/sass/_xm_helpers", "_clearfix";

@import "_glyphicons";
```

This can then be added to any page using the following in a controller:

```php
$this->add_style('glyphicons', 'css/glyphicons.css');
```