Each field in PuppyFW is an array of its own attributes.

## Common field attributes

| Attribute  | Description |
|------------|-------------|
| id         | Field ID. This should be unique for each option |
| title      | Field title. It will be displayed in options page |
| type       | Field type. See the [list of supported field types](#list-of-supported-field-types) |
| desc       | Field description |
| default    | Default value |
| options    | List of choices. Use for fields `checkbox_list`, `radio`, `select` |
| attrs      | Custom HTML attributes for the `input` element of field (some fields don't support this) |
| tab        | Tab id which this field is belonged to. See [tab](#tab) field |
| dependency | Field dependencies definition. See [Field dependencies](#) for more detail |

## List of supported field types

- [text](#text)
- [email](#text)
- [tel](#text)
- [url](#text)
- [number](#text)
- [checkbox](#checkbox)
- [checkbox_list](#checkbox_list)
- [radio](#radio)
- [select]((#select)
- textarea
- image
- images
- map
- editor
- [tab](#tab)
- group
- repeatable

### Text fields

`text`, `email`, `tel`, `url`, `number` are text fields, use common attributes for definition:

```php
array(
	'id'      => 'example_text',
	'title'   => 'Example text',
	'desc'    => 'Example text description',
	'default' => 'Default value',
	'type'    => 'text',
)
```

Min, max, step of `number` field:

```php
array(
	'id'      => 'example_number',
	'title'   => 'Example number',
	'type'    => 'number',
	'attrs'   => array(
		'min'  => 0,
		'max'  => 100,
		'step' => 10,
	),
)
```

### checkbox
A single checkbox input.

**Attributes:**

- `attrs`: will not affect this field.
- `default`: accepts boolean value.

```php
array(
	'id'      => 'checkbox',
	'title'   => 'Checkbox field',
	'type'    => 'checkbox',
	'default' => true,
)
```

### checkbox_list

List of checkbox inputs, allow choosing multiple value.

**Attributes:**

- `attrs`: will not affect this field.
- `default`: accepts array of options value.
- `inline`: accepts boolean value. Default is `false`, checkbox inputs will be display in each line. If `true`, checkbox inputs will be display in a line.

```php
array(
	'id'      => 'checkbox_list',
	'title'   => 'Checkbox list field',
	'type'    => 'checkbox_list',
	'default' => array( 2, 3 ),
	'inline'  => true,
	'options' => array(
		1 => 'Option 1',
		2 => 'Option 2',
		3 => 'Option 3',
		4 => 'Option 4',
	),
)
```

### radio
List of radio inputs, allow choosing only a single value. It supports attributes like [`checkbox_list`](#checkbox_list), except `default` only accepts a single value.

```php
array(
	'id'      => 'radio',
	'title'   => 'Radio field',
	'type'    => 'radio',
	'default' => 2,
	'options' => array(
		1 => 'Option 1',
		2 => 'Option 2',
		3 => 'Option 3',
	),
),
```

### select
A select element.

**Attributes:**

- `multiple`: accepts boolean value. Default is false. If true, this field allows choosing multiple value.
- `default`: accepts a single value if `multiple` is `false`, an array of value if `multiple` is true.

```php
array(
	'id'      => 'select',
	'title'   => 'Select field',
	'type'    => 'select',
	'default' => 3,
	'options' => array(
		1 => 'Option 1',
		2 => 'Option 2',
		3 => 'Option 3',
		4 => 'Option 4',
	),
),
array(
	'id'      => 'multiple_select',
	'title'   => 'Multiple select field',
	'type'    => 'select',
	'multiple' => true,
	'default' => array( 2, 4 ),
	'options' => array(
		1 => 'Option 1',
		2 => 'Option 2',
		3 => 'Option 3',
		4 => 'Option 4',
	),
),
```



*[Working in process]*