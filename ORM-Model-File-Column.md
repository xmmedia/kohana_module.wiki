====== Kohana ======

===== Model/ORM File Column =====

==== Allowed Types using Mimes ====


<code php>
			'field_options' => array(
				'file_options' => array(
					'destination_folder' => UPLOAD_ROOT_GALLERY,
					'name_change_method' => 'id',
					'allowed_types' => array('image/pjpeg', 'image/jpeg'),
					'model_name' => 'Gallery_Photo',
				),
			),
</code>

==== Allowed Types using Extensions ====

<code php>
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
</code>

==== Alternate Filename Display ====

<code php>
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
</code>