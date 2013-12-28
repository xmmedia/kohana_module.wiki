The following are the instructions for setting up TinyMCE and MoxieManager for use with the Content Admin.

Add `application/classes/Auth/ORM.php`. This will set the PHP session key `tinymce_logged_in` that will be used within MoxieManager for authentication. It checks to see if the user has access to the DB admin and the content admin.
```php
<?php defined('SYSPATH') or die('No direct access allowed.');

class Auth_ORM extends XM_Auth {
	protected function complete_login($user) {
		$return = parent::complete_login($user);

		// check to see if the user should have access to the tinymce moxie manager
		// if so set the PHP session key to TRUE
		if (Auth::instance()->logged_in()
			&& (
				Auth::instance()->allowed('content_admin')
				||
				(Auth::instance()->allowed('xm_db_admin') && (Auth::instance()->allowed('xm_db_admin/*/edit') || Auth::instance()->allowed('xm_db_admin/*/add')))
			)) {

			session_start();
			$_SESSION['tinymce_logged_in'] = TRUE;
		}

		return $return;
	}

	public function logout($destroy = FALSE, $logout_all = FALSE) {
		// remove the tinymce session key on logout
		session_start();
		if (array_key_exists('tinymce_logged_in', $_SESSION)) {
			unset($_SESSION['tinymce_logged_in']);
		}

		return parent::logout($destroy, $logout_all);
	}
}
```

Add the following to `application/classes/Controller/Public.php` to add the content admin CSS & JS for users that have the necessary permissions. Also make sure the content admin CSS is added before the public CSS. This may need to modified if you're adding other CSS or JS. Also make sure this is inside a `if ($this->auto_render) {`.
```php
<?php
			$this->add_style('public', 'css/public.css', NULL, array('content_public'), TRUE);
 
			if (Auth::instance()->logged_in() && Auth::instance()->allowed('content_admin')) {
				$this->add_style('content_public', 'xm/css/content_public.css', 'screen')
					->add_script('content_public', 'xm/js/content_public.js');
			}
```