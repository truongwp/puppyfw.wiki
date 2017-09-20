Each field in PuppyFW is an array of its own attributes.

## Common field attributes

| Attribute  | Description |
|------------|-------------|
| id         | Field ID. This should be unique for each option |
| title      | Field title. It will be displayed in options page |
| type       | Field type. See the [list of supported field types](#list-of-supported-field-types) |
| desc       | Field description |
| default    | Default value |
| attrs      | Custom HTML attributes for the `input` element of field if it has |
| tab        | Tab id which this field is belonged to. See [tab](#tab) field |
| dependency | Field dependencies definition. See [Field dependencies](#) for more detail |

## List of supported field types

- [text](#text)
- email
- tel
- url
- number
- checkbox
- checkbox_list
- radio
- select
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


*[Working in process]*