Navigate to your theme config in `themename/app/config.php` and find `$post_formats` variable. 

Now you can simply add your post formats in the array and them will be automatically registered.

	$post_formats = array(
		'aside', 
		'gallery', 
		'link'
	);

For more reference please visit: https://codex.wordpress.org/Post_Formats