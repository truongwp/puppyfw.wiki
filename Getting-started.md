## Register options page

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

### Parameters

**page_title:** *(string)* *(required)* The text to be displayed in the title tags of the page when the menu is selected.

**menu_title:** *(string)* *(required)* The text to be used for the admin menu.

**parent_slug** *(string)* *(optional)*  The slug name for the parent menu.

**capability:** *(string)* *(optional)* The capability required for this menu to be displayed to the user. Default is `manage_options`.

**menu_slug:** *(string)* *(required)* The slug name to refer to this menu.

**position:** *(int)* *(optional)* The position in the menu order this one should appear. Default is 100.

*(See documentation of [`add_submenu_page()`](https://developer.wordpress.org/reference/functions/add_submenu_page/) and [`add_menu_page()`](https://developer.wordpress.org/reference/functions/add_menu_page/) for more detail of above parameters)*

**option_name:** *(string)* *(optional)* Default this parameter is empty, each option will be saved into separate rows in `wp_options` table. If you specify a value, all options will be saved into a row in `wp_options` with given option name.

**fields:** *(array)* *(required)* List fields. See [Defining fields](#) page or file `puppyfw/demo/demo.php` for more information.

## Retrieve option value

PuppyFW doesn't have any functions to get option value. But depending on the value of `option_name`, you can use one of the following two functions:

**If option_name is empty:**

```php
/**
 * Gets option value.
 *
 * @param  string $name    Option ID.
 * @param  mixed  $default Default value.
 * @return mixed
 */
function prefix_option( $name, $default = null ) {
	$value = get_option( $name, $default );

	$value = apply_filters( 'prefix_option_' . $name, $value );
	$value = apply_filters( 'prefix_option', $value, $name );

	return $value;
}
```

**If option_name is not empty:**

```php
/**
 * Gets option value.
 *
 * @param  string $name    Option ID.
 * @param  mixed  $default Default value.
 * @return mixed
 */
function prefix_option( $name, $default = null ) {
	$options = get_option( 'option_name', array() );

	$value = isset( $options[ $name ] ) ? $options[ $name ] : $default;

	$value = apply_filters( 'prefix_option_' . $name, $value );
	$value = apply_filters( 'prefix_option', $value, $name );

	return $value;
}
```
