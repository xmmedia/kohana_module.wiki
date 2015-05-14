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

- removing `.gitignore`