Form tag for files:
```php
<?php 
echo Form::open($uri, array(
	'enctype' => 'multipart/form-data',
	'method' => 'post',
)); 
?>
```