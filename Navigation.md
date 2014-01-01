The XM module has a navigation system built into it. It uses config files to generate an unordered list. By default, the XM Template has styling to into a horizontal plus vertical drop downs.

For the structure of the config (includes inline documentation), see: https://github.com/xmmedia/kohana_module/blob/kohana_v3.3/master/config/nav.php

To display a nav/menu:
```php
<?php
echo Nav::get('nav_name');
```