CL4 & CL4Base have been combined with XM to simplify setup (and a number of other reasons related to coding).

Here are instructions and changes that need to be made to update to Kohana 3.3.1:

### Submodules

The cl4, cl4base, cl4_docroot modules need to be removed.

1. Delete the relevant section from the .gitmodules file.
2. Delete the relevant section from .git/config.
3. Run `git rm --cached html/cl4/ && git rm --cached modules/cl4 && git rm --cached modules/cl4base`
4. Delete the folders: `rm -rf html/cl4/ && rm -rf modules/cl4/ && rm -rf modules/cl4base/`
4. Commit the now untracked submodule files.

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