We've changed to using [Glyphicons](http://glyphicons.com).

A few changes are needed to the CSS to make the SASS compile. These changes are based on not needing the icons for the public pages. If there are needed, the difference is in step #2.

*  In base.scss, remove the following lines:
```scss
$xm_icons-layout: smart;
$xm_icons-sprite-dimensions: true;
@import "xm_icons/*.png";

$xm_arrows-layout: smart;
$xm_arrows-sprite-dimensions: true;
@import "xm_arrows/*.png";

$xm_file_types-layout: smart;
$xm_file_types-sprite-dimensions: true;
@import "xm_file_types/*.png";
```

*  Add `"_glyphicons"` to the list of imports in `private.scss`, for exmaple:
```scss
@import "jquery-ui", "_glyphicons";
```

*  Remove the icon symlinks and sprites in `html/images`:
```
xm/images
xm/images/xm_arrows
xm/images/xm_file_types
xm/images/xm_icons
```

* Delete the `link_icons.sh` script in the root of the repo (no longer needed).
* `loading.gif` has been replaced with an icon spinner, used as `HTML::icon('refresh spin')` or `<span class="glyphicons refresh spin"></span>`. `loading.gif` can be deleted once replaced.

You should then be able to compile the SCSS without any errors.