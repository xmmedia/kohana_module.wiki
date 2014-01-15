We've recently added 3 new pieces to the xm module:

* Grunt – for SASS, compass and minification
* Error Admin – for tracking and viewing errors
* Nav – for creating navigation/menus

We also remove jQuery UI from the public pages.

### Grunt

To add grunt, you need to do the following.

Copy these files from the [XM Template](https://github.com/xmmedia/xm_template) into your project:

* `package.json`
* `Gruntfile.js`
* `.gitignore` (either copy or just add `npm_modules` to the list)

The run `npm install`. This will download and install all the modules listed in `package.json`.

The run `grunt` to compile all the files. Watch for errors.

To automatically compile CSS & JS files while working on the site, just run `grunt watch` from the root of the site.

### Error Admin

To setup the error admin, first create the 2 tables and add the permission:

```sql
CREATE TABLE `error_group` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `file` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `line` int(10) unsigned NOT NULL,
  `data` mediumtext COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `error_log` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `error_group_id` int(10) unsigned NOT NULL,
  `datetime` datetime NOT NULL,
  `message` varchar(1024) COLLATE utf8_unicode_ci NOT NULL,
  `file` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `line` int(10) unsigned NOT NULL,
  `code` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `trace` longtext COLLATE utf8_unicode_ci NOT NULL,
  `url` varchar(1024) COLLATE utf8_unicode_ci NOT NULL,
  `remote_address` varchar(15) COLLATE utf8_unicode_ci NOT NULL,
  `server` mediumtext COLLATE utf8_unicode_ci NOT NULL,
  `post` mediumtext COLLATE utf8_unicode_ci NOT NULL,
  `get` mediumtext COLLATE utf8_unicode_ci NOT NULL,
  `files` mediumtext COLLATE utf8_unicode_ci NOT NULL,
  `cookie` mediumtext COLLATE utf8_unicode_ci NOT NULL,
  `session` mediumtext COLLATE utf8_unicode_ci NOT NULL,
  `html` longtext COLLATE utf8_unicode_ci NOT NULL,
  `resolved` tinyint(1) unsigned NOT NULL,
  PRIMARY KEY (`id`),
  KEY `datetime` (`error_group_id`,`datetime`,`resolved`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- you may need to adjust the permission ID
INSERT INTO `permission` VALUES (30, 'error_admin', 'Error Admin', 'Gives full access to the Error Admin.');
INSERT INTO `group_permission` VALUES (NULL, 1, 30);
```
