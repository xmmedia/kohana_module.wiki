#### 20150124 - SASS Media Query Mixins
Changing the SASS media query mixin names:
- `respond_to_min()` -> `mq()`
- `respond_to()` -> `mq_max()`
- `respond_to_retina()` -> `mq_retina()`

[Commit](/xmmedia/xm_template/commit/f0a5a131eedfd34123d28a59af9ddf81e5290b21)

#### 20150114 - libSASS & CSS Sourcemaps
Switched to libSASS (from Ruby SASS) which allowed the generation of proper CSS sourcemaps (combined with autoprefixer, etc). There maybe some compatibility problems with libSASS, but there was one in the template: extending multiple classes isn't allowed.  
[Commit](/xmmedia/xm_template/commit/cd9c2f8aa0cdaa1c7a350f9be3a457e17b53428c) & [Commit](/xmmedia/xm_template/commit/265847b9c0914eb8a16717b04912e76fdf044146)

#### 20141107 - `include()` to `file_get_contents()` in head view
Include returns an extra boolean (ends up as `1` in output).

#### 20140728 - Changing how the Debug & Error Emails are Determined
Add `debug_email` and `allowed_debug_emails` to `application/config/xm_mail.php`. Remove `error_email` and if you don't want all emails copied to an address, remove `log_email`.  
Add new config `application/config/error_admin.php` with the config param `error_email`.  
[See what the mean here.](/xmmedia/kohana_module/blob/kohana_v3.3/master/config/xm_mail.php)  
[Commit](/xmmedia/xm_template/commit/440f9992df2604b61619c8ab946ebee807cf6b6d)

#### 20140725 - Updating [gulp-ruby-sass](/sindresorhus/gulp-ruby-sass) to v0.7.0
gulp-ruby-sass now requires a `container` option when multiple processes are running at the same time, for example: `container : 'local_sass'`   
[Commit](/xmmedia/xm_template/commit/1267462b72db94a0586a941a66e76a89c101db21)

#### 20140721 - Gulp [svgmin](/ben-eb/gulp-svgmin)
Adding the svgmin task to gulp to minify SVGs. The task is also set as dependency on the `styles` task to make sure SVGs are minified before being included in the CSS.  
[Commit](/xmmedia/xm_template/commit/c5cf462809119b3b2ea54b0d0ca73cd52a136bd2)

#### 20140626 - Changing to [Gulp](http://gulpjs.com/), Removing Compass, Sourcemaps
This is mainly because Grunt has lost it's appeal in the developer community. The CSS shouldn't have any real changes, other than maybe an extra view lines unless you're using a lot of mixins of Compass. New sourcemap files will also be created for JavaScript.

1. Copy [`package.json`](/xmmedia/xm_template/blob/kohana_v3.3/master/package.json) from the XM Template.
2. Delete the `node_modules` directory and then run `npm install` to install the new node modules. (Deleting the `node_modules` dir is not required, but makes for a cleaner site.)
3. Add [`gulpfile.js`](/xmmedia/xm_template/blob/kohana_v3.3/master/gulpfile.js) to the root of the site/repo from the XM Template.
4. Move any additions from `Gruntfile.js` to `gulpfile.js`. Most of these can be added in the paths var. See the [XM Cart setup instructions](/xmmedia/xm_cart/wiki/Setup-Install) for what to put in for the cart.
5. The JavaScript source files have been moved into the directory `src` (to help separate them from the minified files – makes it easier in the Gulp watch). This includes the XM module JS files: `html/js/` -> `html/js/src`.
6. If the Compass mixin `inline-image()` is used, it can just be replaced with `url()`. The Gulp config has builtin code convert SVG's into data URIs, but can be customized to support other types as well. Gulp is set to inline *all* images within the CSS, so be careful what is set in base64 config.
7. Remove the `compass` import from all files.
8. In `base.scss` remove the Compass mixin from the `$debug_msg_img` var value. Will likely become: `$debug_msg_img: url('/xm/images/message-debug.gif');`
9. Recompile all files with `gulp`

[Changes](/xmmedia/xm_template/compare/9fde9fba5599b20b84470ce7403d98bce7208f7a...kohana_v3.3/master) – includes update to jQuery UI

#### 20140601 - TinyMCE/Moxiemanager Config Changes
A bunch of changes to the configuration to TinyMCE and Moxiemanager. These have been documented in the [TinyMCE & Content Admin page](/xmmedia/kohana_module/wiki/TinyMCE-for-Content-Admin). Here's the [diffs for the wiki](/xmmedia/kohana_module/wiki/TinyMCE-for-Content-Admin/_compare/702b1ff0bd46c5b1ec2f56d69f0594a23555d630...a0aa35daf6447e779a5d65e8c6ae084742be96a5). Includes configuring the favourites, history and cache in Moxiemanager and check for data store directory plus creation.     
These changes won't break existing installs, but it'd be recommended to do them.

#### May 26, 2014 - Phone with Extension Validation
Added validation for phone numbers with extensions as the regular validation won't work because the length is not within the valid list. To use this validation method: `array('phone_with_ext'),`
[Commit](/xmmedia/kohana_module/commit/0980ea9f4b49e314938cd8bd57b3616d1a3f7e73)

#### May 10, 2014 – ORM Default Value Change for Add Mode
Instead of using `empty()` to determine if a field value is empty on `add`, the field/column must now be `=== NULL`. If this doesn't work for your project, you can override `ORM::field_value()`.   
[Commit](/xmmedia/kohana_module/commit/541035d9307387db64092039a7bfac7d588a2923)

#### May 9, 2014 – Modernizr to base.min.js
Modernizr has been moved to `base.min.js`, while `html5shiv.min.js` has been inlined in the header in an <IE9 conditional. This means adding `modernizr.min.js` to the `base.min.js` uglify config in `Gruntfile.js` and modifying the `head.php` view(s).  
This changed is based on the comments by [Paul Irish](/Modernizr/Modernizr/issues/878#issuecomment-41448059).  
[Commit](/xmmedia/xm_template/commit/32121edd77fdeb74f7870471262328abc92fbbb0) & [Commit](/xmmedia/xm_template/commit/2f3a9479eb713f9b57dc1c982c515ef86661eb52)

#### May 8, 2014 – Beanstalk Deploy Script Changes
Changing the Beanstalk deploy script to use `minion` and also making the deploy script executable.  
[Commit](/xmmedia/xm_template/commit/9d00083d45b688b049dbf870db73c6f36f7fd302)

#### April 22, 2014 – DB Change Controller
Removed the DB Change Controller – not really used any more nor was it as secure as it could have been. Includes removing the permission:
```sql
DELETE FROM `group_permission` WHERE `permission_id` = (SELECT `id` FROM `permission` WHERE `permission` = 'db_change/index');
DELETE FROM `permission` WHERE `permission` = 'db_change/index';
```
[Commit](/xmmedia/kohana_module/commit/2c7a8d29dd26a090a2890a5c7bf0866acdbcdbf3)

#### April 22, 2014 – MySQLi
Added support for MySQLi by pulling in the classes from the Kohana Database module.  
To change existing sites to MySQLi (recommended), change the database config `type` to `MySQLi`  
[Commit](/xmmedia/kohana_module/commit/b267cce24ae423aa6f4cf9552c1702daa9304443) + Additional changes on Apr 29, 2014 related to change scripts and the SQL parser

#### April 12, 2014 – `ORM::save_values()` Fix
`ORM::save_values()` no longer allows setting of the primary key or retrieval of the record. This is a security fix so users can't load other DB records by changing the post. Check to make sure any uses of `save_values()` are on already loaded or new models.

#### April 10, 2014 – Profile edit changes
The profile edit was made into a more customized form. If customizations were made to this form within the app, they may need to be tweaked.
* `Model_User_Profile` and `Model_User_Password` have been removed. `Model_User_Profile` has been replaced with `Model_User_Profile::set_for_profile_edit()`.
* The password change form has been moved to a separate page/action with a separate view.
* An additional style sheet, `xm/css/account.css` has been added to customize the look for the account page.

#### March 23, 2014 – Removed Extra JS in base.js: numeric & checkbox helpers
If still needed them, they can be found here:
* [JS Force Numbers Only](/xmmedia/kohana_module/wiki/JS-Force-Numbers-Only)
* [JS Checkbox Helpers](/xmmedia/kohana_module/wiki/JS-Checkbox-Helpers)

#### March 22, 2014 – Updated Retina Media Query
Updated the ["retina" media query](/xmmedia/xm_template/blob/kohana_v3.3/master/html/css/sass/_media.scss#L41) to be more future proof.

#### March 18, 2014 – Moving to Local Copies of jQuery
Because of the minor speed difference and possible speed increase, we've changed to local copies of jQuery and jQuery UI (including the UI images). The template includes a customized version of jQuery UI including only Datepicker & Dialog (along with any required additional pieces).

1. Update the XM modules.
2. Copy the jQuery UI images from the template images dir: `/html/images/jqueryui/`
3. If you want to update the local version of jQuery and/or jQuery UI, copy the JS files from the template.
4. Update `Gruntfile.js` to include `jquery.min.js` in `base.min.js` and `jquery-ui.min.js` in `private.min.js`. If jQuery UI is needed on the public side of the site, move `jquery-ui.min.js` to `base.min.js`.
5. Remove the unset of `jquery_ui` from `Controller_Public` (it's no longer added separately): `unset($this->scripts['jquery_ui']);`
6. Change the jQuery UI image path to: `$jquery_ui_images: "/images/jqueryui/";`
7. Move the jQuery UI date picker defaults to `private.js` (from base.js).
8. Run `grunt` to recompile JS files.
9. Make sure any other instances of `ajax.googleapis.com` have been removed/replaced.

#### March 2, 2014 – Updating [Normalize.css](http://necolas.github.io/normalize.css/)
Normalize has been updated v3.0.0  
[Commit](/xmmedia/xm_template/commit/309b89ef434614006b2b8819c4d63618ea86e493)

#### February 25, 2014 – [Glyphicons & Spinner](/xmmedia/kohana_module/wiki/Glyphicons)

#### February 24, 2014 – New `%clearfix`
Updated the `_clearfix.scss` file with a new version from http://nicolasgallagher.com/micro-clearfix-hack/. By default works on on IE8+, but option for IE6+. It uses both the `::before` and `::after` pseudo elements so make sure no elements that `@extend %clearfix` don't also use them.  
[Commit](/xmmedia/xm_template/commit/703edc8ba9e95f6ebfaec1ca2a0a7f7550c2f432)

#### February 17, 2014 – New Grid to Min-Width
The grid has been changed to use `min-width` instead of `max-width`.  
[Commit](/xmmedia/xm_template/commit/e82a89f9a62eef4564ed41bca01a7cf1e5e2b2da)

#### Previous Changes
[Adding Grunt, Error Admin & Nav](/xmmedia/kohana_module/wiki/Adding-Grunt,-Error-Admin-&-Nav)  
[Removing CL4 & Updating XM](/xmmedia/kohana_module/wiki/Removing-CL4-&-Updating-XM)