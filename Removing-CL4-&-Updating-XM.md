CL4 & CL4Base have been combined with XM to simplify setup (and a number of other reasons related to coding).

These changes have all been completed on the [XM Template](https://github.com/xmmedia/xm_template).

Here are instructions and changes that need to be made to update to Kohana 3.3.1:

### Additional Changes
Additional changes are included on the [Adding Grunt, Error Admin & Nav](https://github.com/xmmedia/kohana_module/wiki/Adding-Grunt,-Error-Admin-&-Nav) and [Glyphicons & Spinner](https://github.com/xmmedia/kohana_module/wiki/Glyphicons) pages.

### Submodules

The cl4, cl4base, cl4_docroot modules need to be removed. This can either be done by following the instructions below or by right clicking on the submodules in Tower, up to step 6.

1. Delete the relevant section from the .gitmodules file.
2. Delete the relevant section from .git/config.
3. Run `git rm --cached html/cl4/ && git rm --cached modules/cl4 && git rm --cached modules/cl4base`
4. Delete the folders: `rm -rf html/cl4/ && rm -rf modules/cl4/ && rm -rf modules/cl4base/`
5. Commit the now untracked submodule files.
6. Remove the modules from `bootstrap.php`.
7. Replace these 2 lines in `html/index.php`
```php
<?php
// set a path for xm which will be used on our extension of Kohana so we can use the xm exception handler
define('XM_PATH', realpath(MODPATH . 'xm') . DIRECTORY_SEPARATOR);
```
8. Change `CL4_PATH` to `XM_PATH` in `application/classes/Kohana.php`.
9. Run the submodule update script as [found here](/xmmedia/xm_template/wiki/Setting-Up-a-Site-Using-the-XM-Template#submodule-scripts).

### Database
```sql
UPDATE `permission` SET `permission` = REPLACE(`permission`, 'cl4admin', 'xm_db_admin');
```

The following is are a couple db updates that are also included in the latest version of the the XM library:
```sql
ALTER TABLE `group` ADD `privileged` TINYINT( 1 ) UNSIGNED NOT NULL;
INSERT INTO `permission` VALUES (NULL, 'user_admin/group/privileged', 'User Admin - Access to Privileged Groups', 'Allows the user to add and remove privileged groups from a user or change the permissions on the groups.');
-- add the permission to the sys admin & admin groups, but will need to set the perm ID from the previous query
-- also make sure that the sys admin & admin groups are IDs 1 & 2
INSERT INTO `group_permission` VALUES(NULL, 1, [???]);
INSERT INTO `group_permission` VALUES(NULL, 2, [???]);
-- Add some keys
ALTER TABLE `group` ADD INDEX `name` (`name`);
ALTER TABLE `group` ADD INDEX `name_privileged` (`name`, `privileged`);

-- remove the user.reset_token field and replace with user_reset
ALTER TABLE `user` DROP `reset_token`;
CREATE TABLE `user_reset` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int(10) unsigned NOT NULL,
  `token` char(32) COLLATE utf8_unicode_ci NOT NULL,
  `datetime` datetime NOT NULL,
  `browser` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `ip_address` varchar(15) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `user_id` (`user_id`,`token`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```

### CSS
1. Change all cl4 imports and mixins (a find/replace will probably work). In most cases, cl4 changes to xm (although there will likely be a few of these).
2. Copy the compass scripts from the template site.
3. Remove the the cl4 folders and sprite images inside the images dir.
4. Update the `base.scss`, `_login.scss`, `_private_nav.scss`, `_media.scss`, and `_normalize.scss` (careful if you need need old IE support) from the template—may need to re-add the additional menus to lists/items.
6. If you've fully updated the CSS, also replace any `@extend .clearfix;` with `@extend %clearfix;`
7. The `add_nbsp` option has been removed from `Form::checkboxes()` and `Form::radios()`. This may require adding additional CSS to get the checkboxes to aline properly. Also, horizontal checkboxes no longer have `&nbsp;`s between them.
8. See [Adding Grunt, Error Admin & Nav](https://github.com/xmmedia/kohana_module/wiki/Adding-Grunt,-Error-Admin-&-Nav) for compiling the CSS & JS.

### JavaScript
In most cases, cl4 can be replaced with xm.

1. In `html/js/private.js` and possibly `html/js/public.js`, change the codekit prepends for cl4 to xm.
2. Manually compile both files in codekit.
3. The variable `cl4_in_debug` has changed to `in_debug` in the default views.
4. Copy over modernizr checking to see if any additional features have been included/added.
4. Note: `jquery.outside.js` is no longer used so it can be removed.
5. If jQuery UI is not used on the public pages, add the following to `Controller_Public`:
```php
<?php
		// remove jQuery UI if it exists since we typically don't need it for public sites
		if ($this->auto_render && isset($this->scripts['jquery_ui'])) {
			unset($this->scripts['jquery_ui']);
		}
```
Also, remove the jQuery UI import in `base.scss` and move it to `private.scss`. In `css/scss/_vars.scss` you'll also need to add `$jquery_ui_images: "//ajax.googleapis.com/ajax/libs/jqueryui/1.10.4/themes/smoothness/images/";`.

### Views
Some of the views have been reorganized.
* Views have been changed from `cl4/cl4[name]` to `xm/[name]`, so `cl4/cl4account` to `xm/account`, `cl4/cl4admin` to `xm/db_admin`, and `cl4/cl4login` to `xm/login`.
* The `base/header.php` file has been mostly replaced with the `Nav` class. Any additional admin nav items will need moved to `application/config/nav.php` (although the header will continue to work without these changes). Documentation can be found here: https://github.com/xmmedia/kohana_module/wiki/Navigation

### Server
When updating the server, delete the following folders:
* `html/cl4`
* `modules/cl4`
* `modules/cl4base`

Note that Beanstalk deployments don't automatically delete these folders.

### PHP
In most cases, replacing cl4 with xm works, but it's recommended to check for the following special cases first:
- `cl4admin` changes to `xm_db_admin`.
- `CL4::` changes to `XM::`
- `CL4File::` changes to `XMFile::` and `new CL4File` to `new XMFile`.
- If the project extends `XM_File`, it will need to be changed to `XM_XMFile`.
- Rename any config files that start with cl4, to xm_, such as `cl4login.php` to `xm_login.php` and `cl4admin.php` to `xm_db_admin.php`
- Rename messages file in a similar fashion to the config files, for example `cl4admin` to `xm_db_admin` and rename instances of these in the code.
- Removed `save_and_mail()` from `Model_Contact`. Instead use the [contact action template](/xmmedia/kohana_module/wiki/Contact-Action-Template).
- The xm module no longer uses the `SHORT_NAME` constant. It uses `LONG_NAME` instead. `APP_VERSION` can also be removed.

### Other
- In `html/humans.txt`, change the PHP line to: `PHP, Kohana, XM Kohana Module`
- Do a search for all instances of cl4. It may work to do a find/replace, but there's a good chance it will also cause problems and will need to reviewed closely.