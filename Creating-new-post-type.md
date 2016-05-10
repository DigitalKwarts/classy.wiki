First of all you need to go to your theme config in `themename/app/config.php` and find `$post_types` variable. That is a simple array, so to insert a new post type just add a new value like:

	'gallery' => array(
		'config' => array(
			'public' => true,
			'exclude_from_search' => true,
			'menu_position' => 20,
			'has_archive'   => true,
			'supports'=> array(
				'title',
				'editor',
				'page-attributes',
				),
			'show_in_nav_menus' => true,
			),
		'singular' => 'Gallery',
		'multiple' => 'Galleries',
	),