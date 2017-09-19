To get started, add the code below to your themes or plugins file:

```php
function prefix_register_options( $framework ) {
	$framework->add_page( array(
		'page_title'  => 'PuppyFW',
		'menu_title'  => 'PuppyFW',
		'capability'  => 'manage_options',
		'menu_slug'   => 'puppyfw',
		'option_name' => 'puppyfw_test', // Leave empty if you want to store options to seperate rows.
		'position'    => 100,
		'fields'      => array(
			// Define fields here.
			array(
				'id'      => 'text',
				'title'   => 'Text field',
				'desc'    => 'This is an example of text field',
				'default' => 'Default value',
				'type'    => 'text',
			),
			array(
				'id'      => 'textarea',
				'title'   => 'Textarea field',
				'desc'    => 'This is an example of textarea field',
				'type'    => 'textarea',
			),
		),
	) );
}
add_action( 'puppyfw_init', 'prefix_register_options' );
```

The above code registers an options page with a text field and a textarea field.

## Parameters

**page_title:** *(required)* The text to be displayed in the title tags of the page when the menu is selected.

**menu_title:** *(required)* The text to be used for the admin menu.

**parent_slug** *(optional)*  The slug name for the parent menu.

**capability:** *(optional)* The capability required for this menu to be displayed to the user. Default is `manage_options`.

**menu_slug:** *(required)* The slug name to refer to this menu.

**position** *(optional)* The position in the menu order this one should appear. Default is 100.

See [https://developer.wordpress.org/reference/functions/add_submenu_page/](https://developer.wordpress.org/reference/functions/add_submenu_page/) and [https://developer.wordpress.org/reference/functions/add_menu_page/](https://developer.wordpress.org/reference/functions/add_menu_page/) for page parameters.

For defining fields, please see file `puppyfw/demo/demo.php`. You can also include that file to view the demo.