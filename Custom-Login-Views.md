Details on how to customize the login, forgot password, timed out, and no access views so they match the look of the public template/pages.

**Controller**  
Make the login controller essentially a public controller. In it's simpliest form, this means removing the private CSS & JS and adding the public CSS (and maybe JS).

```php
<?php defined('SYSPATH') or die('No direct script access.');
 
class Controller_Login extends Controller_XM_Login {
	public $template = 'public/template';
 
	public function before() {
		parent::before();
 
		if (isset($this->styles['private'])) {
			unset($this->styles['private']);
		}
		if (isset($this->scripts['private'])) {
			unset($this->scripts['private']);
		}
 
		if ($this->auto_render) {
			$this->add_style('public', 'css/public.css');
		}
	}
}
```

**Views**  
Copy the login views to the application folder and modify as needed: `application/views/xm/login`

* application/views/xm/login/forgot.php
* application/views/xm/login/forgot_reset.php
* application/views/xm/login/login.php
* application/views/xm/login/no_access.php
* application/views/xm/login/timed_out.php

**CSS**  
Move `_login.scss` from `private.scss` to `public.scss` and then customize as needed.