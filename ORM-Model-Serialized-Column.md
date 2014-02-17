Sets the columns as serialized columns.

```php
<?php
	/**
	 * Auto-serialize and unserialize columns on get/set.
	 * @var array
	 */
	protected $_serialize_columns = array('field_name');
```

You may also want to set the `field_type` for the column to: `Serializable`