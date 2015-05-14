If you have any existing site, this is how to move the content in the Content Admin.

Before starting, you may want to empty the `content` table: `TRUNCATE content;`

1. Create the page in the "Content - Page" table (Admin > DB Admin > Content - Page). This will allow users to select a piece of content and show it on the related page. All the website pages can be added at once, or as each block is added to the content admin.
1. Add a new block/record in the "Content" table (Admin > DB Admin > Content). The fields that need to be filled out are:
  - Code – This is the unique identifier that will be used to reference the block of content when displaying it.
  - Name – The name of the block that will be displayed to the user.
  - Content Page (optional, but recommended) – The page on which the content exists. Selected from the list in Content - Page.
  - Description (optional, but recommended) – Any description you want to give the user to help them determine where it's display or what's in the block. The instructions should be used for any specific instructions for that block.
  - Content – The actual content. I would recommend copying the HTML into the source view (Tools > Source code) as this will probably result in a cleaner starting point. Only move the content that won't be messed up by the editor/WYSIWYG (TinyMCE) when edited by the user.
1. Once added, the HTML in the view can be replaced with: `<?php echo Content::display('[code]'); ?>` where `[code]` is replaced with the code entered in step #2.

### Reusable View
If any of the views are duplicates other than the code for the content, it's also possible to create a `default` view that can be reused. The view might be named `default` and put directly in the `application/views` folder and would look something like:
```php
<div class="container">
	<?php echo Content::display($content); ?>
</div>
```

Using it would look something like:
```php
$this->template->body_html = View::factory('default')
	->set('content', '[code]');
```

### Finalizing/Releasing
After some or all of the content is moved into the admin, and you want to release the changes:

1. Create a new change script. In here you'll put the export/dump from MySQL to recreate the records on the live site. If you truncated the `content` table, the first line will need to be: `TRUNCATE content;`
1. In PHPMyAdmin, export the `content_page` and `content` tables. Paste the SQL into the change script.
1. Delete the `.gitignore` file in `changes_scripts` if it hasn't already been (so you can commit the change script to git).

Commit everything, release and provided the change script runs successfully, the content will now be editable through the content admin.