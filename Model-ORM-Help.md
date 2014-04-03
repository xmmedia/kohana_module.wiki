Adding the following will display information for the user on the entry form.

```php
<?php
	protected $_options = array(
		'add_field_help' => TRUE,
	);
 
	protected $_field_help = array(
		'field_name' => array(
			'add_edit' => 'Help',
		),
	);
	// *** or ***
	protected $_field_help = array(
		'field_name' => array(
			'add' => 'Help',
			'edit' => 'Help',
		),
	);
```