CL4 & CL4Base have been combined with XM to simplify setup (and a number of other reasons related to coding).

Here are the changes that need to happen in a site to make the change:

### Database
```sql
UPDATE `permission` SET `permission` = REPLACE(`permission`, 'cl4admin', 'xm_db_admin');
```

### JavaScript
The variable `cl4_in_debug` has changed to `in_debug` in the default views.

### Views
Some of the views have been reorganized.
* Views have been changed from `cl4/cl4[name]` to `xm/[name]`, so `cl4/cl4account` to `xm/account`, `cl4/cl4admin` to `xm/db_admin`, and `cl4/cl4login` to `xm/login`.

### Server
When updating the server, delete the following folders:
* `html/cl4`
* `modules/cl4`
* `modules/cl4base`
Note that Beanstalk deployments don't automatically delete these folders.