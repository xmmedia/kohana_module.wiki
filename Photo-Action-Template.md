**Action to Generate Scale Image**

Also includes functionality to only generate a resized image if the original is larger than the size wanted.

### Route

``` php
<?php
Route::set('gallery_photo', 'gallery/photo/<id>/<size>(.<timestamp>).jpg')
	->defaults(array(
		'controller' => 'Gallery',
		'action' => 'photo',
));
```

### Action

``` php
<?php
	/**
	 * Generates a resized photo.
	 *
	 * @return void
	 */
	public function action_photo() {
		$photo = ORM::factory('Gallery_Photo', $this->request->param('id'));
		if ( ! $photo->loaded()) {
			throw new HTTP_Exception_404('The photo could not be found');
		}

		$sizes = array(
			'thumb' => array(240, 170, Image::AUTO),
			'large' => array(1000, 1000, Image::AUTO),
			// Open Graph image, for Facebook
			'og_image' => array(1500, 1500, Image::PRECISE),
		);

		$size = strtolower($this->request->param('size'));
		if ( ! isset($sizes[$size])) {
			$size = 'thumb';
		}

		$custom_size = FALSE;
		$viewport_size = $this->request->query('viewport_size');
		if ( ! empty($viewport_size)) {
			$viewport_size = explode('x', $viewport_size);
			if (count($viewport_size) < 2) {
				$viewport_size = NULL;
			} else {
				$viewport_size[0] = (int) $viewport_size[0];
				$viewport_size[1] = (int) $viewport_size[1];

				$viewport_extra_space = 100;
				if (($sizes[$size][0] + $viewport_extra_space) > $viewport_size[0] || ($sizes[$size][1] + $viewport_extra_space) > $viewport_size[1]) {
					$custom_size = TRUE;
					$sizes[$size][0] = $viewport_size[0] + $viewport_extra_space;
					$sizes[$size][1] = $viewport_size[1] + $viewport_extra_space;
				}
			}
		}

		$dir_path = UPLOAD_GALLERY . DIRECTORY_SEPARATOR . 'scaled' . DIRECTORY_SEPARATOR . $size . ($custom_size ? '_custom' : '') . DIRECTORY_SEPARATOR;
		$resize_image_path = $dir_path . pathinfo($photo->filename, PATHINFO_FILENAME) . '.jpg';

		if ( ! file_exists($resize_image_path) || $custom_size) {
			if ( ! is_dir($dir_path)) {
				mkdir($dir_path, 02777, TRUE);

				// Set permissions (must be manually set to fix umask issues)
				chmod($dir_path, 02777);
			}

			if ( ! file_exists($photo->get_filename_with_path('filename'))) {
				throw new Kohana_Exception('The original gallery photo is missing: :image', array(':image' => $photo->get_filename_with_path('filename')));
			} else {
				$image = Image::factory($photo->get_filename_with_path('filename'))
					->background('#fff');

				$resize = $sizes[$size];

				// if both the width and the height are less than the resized one, don't resize it and just use the original
				if ($image->width <= $resize[0] && $image->height <= $resize[1]) {
					copy($image->file, $resize_image_path);
				} else {
					$image->resize($resize[0], $resize[1], $resize[2])
						->save($resize_image_path);
				}
			}
		} // if

		$this->response->send_file($resize_image_path, 'gallery_photo-' . $photo->pk() . '.jpg', array('inline' => TRUE, 'delete' => $custom_size));
	} // function action_photo
```

### Model Method

```php
	/**
	 * Generates the URI for the photo.
	 *
	 * @param   string  $size  The size to include in the URI.
	 *
	 * @return  string
	 */
	public function photo_uri($size) {
		return Route::get('gallery_photo')->uri(array(
			'id' => $this->pk(), 
			'size' => $size, 
			'timestamp' => $this->timestamp(),
		));
	}

	/**
	 * Returns the timestamp of the photo or NULL if the file doesn't exist.
	 *
	 * @return  int
	 */
	public function timestamp() {
		$file_path = $this->get_filename_with_path('filename');
		if (file_exists($file_path)) {
			return filemtime($file_path);
		} else {
			return NULL;
		}
	}
```