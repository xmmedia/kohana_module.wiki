Form tag for files:
```php
<?php 
echo Form::open($uri, array(
	'enctype' => 'multipart/form-data', // todo: maybe only include this if a file type column is present?
	'method' => 'post',
)); 
?>
```