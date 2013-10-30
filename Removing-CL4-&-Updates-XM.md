CL4 & CL4Base have been combined with XM to simplify setup (and a number of other reasons related to coding).

Here are the changes that need to happen in a site to make the change:

```sql
UPDATE `permission` SET `permission` = REPLACE(`permission`, 'cl4admin', 'xmadmin');
```

**JavaScript:** the variable `cl4_in_debug` has changed to `in_debug` in the default views.

**Views:** some of the views have been reorganized.
* `cl4/forms` has moved to `forms`