### Allowed Types using Mimes

```php
			'field_options' => array(
				'file_options' => array(
					'destination_folder' => UPLOAD_ROOT_GALLERY,
					'name_change_method' => 'id',
					'allowed_types' => array('image/pjpeg', 'image/jpeg'),
					'model_name' => 'Gallery_Photo',
				),
			),
```

==== Allowed Types using Extensions ====

```php
			'field_options' => array(
				'file_options' => array(
					'add_sts_path' => TRUE,
					'destination_folder' => UPLOAD_ROOT_GALLERY,
					'name_change_method' => 'id',
					'ext_check_only' => TRUE,
					'allowed_extensions' => array('pdf'),
					'model_name' => 'Gallery_Photo',
				),
			),
```

==== Alternate Filename Display ====

```php
			'field_options' => array(
				'file_options' => array(
					'destination_folder' => UPLOAD_ROOT_GALLERY,
					'name_change_method' => 'id',
					'original_filename_column' => NULL,
					'alternate_filename_display' => 'Download',
					'ext_check_only' => TRUE,
					'allowed_extensions' => array('pdf'),
					'model_name' => 'Gallery_Photo',
				),
			),
```