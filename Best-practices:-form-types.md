## No short name aliases
Short form type aliases (`text`, `checkbox`) are incompatible with Symfony 3 and prevent IDE introspection. Instead, use fully qualified class names, or FQCNs. FQCNs have worked since long before Symfony 2.8.

### Finding violations
In your IDE, search for this regex in *.php files:  
`->(add\s*\(\s*['"][^'"]*['"]\s*,|createForm\s*\()\s*(new\s+|(['"][^'"\\]*['"]))`

On your shell:
```sh
grep -P -- '->(add\s*\(\s*['\''"][^'\''"]*['\''"]\s*,|createForm\s*\()\s*(new\s+|(['\''"][^'\''"\\]*['\''"]))' \
   `find application/src -type f -name '*Type.php' -or -wholename '*/Controller/*.php'`
```

### Updating standard types
|Before|After|
|---|---|
|'checkbox'|'Symfony\Component\Form\Extension\Core\Type\CheckboxType'|
|'choice'|'Symfony\Component\Form\Extension\Core\Type\ChoiceType'|
|'collection'|'Symfony\Component\Form\Extension\Core\Type\CollectionType'|
|'entity'|'Symfony\Bridge\Doctrine\Form\Type\EntityType'|
|'file'|'Symfony\Component\Form\Extension\Core\Type\FileType'|
|'hidden'|'Symfony\Component\Form\Extension\Core\Type\HiddenType'|
|'integer'|'Symfony\Component\Form\Extension\Core\Type\IntegerType'|
|'number'|'Symfony\Component\Form\Extension\Core\Type\NumberType'|
|'text'|'Symfony\Component\Form\Extension\Core\Type\TextType'|
|'textarea'|'Symfony\Component\Form\Extension\Core\Type\TextareaType'|

### Updating Mapbender-/FOM-specific types
|Before|After|
|---|---|
|'app_layerset'|'Mapbender\CoreBundle\Element\Type\LayersetAdminType'|
|'acl'|'FOM\UserBundle\Form\Type\ACLType'|
|'ace'|'FOM\UserBundle\Form\Type\ACEType'|
|'iconclass'|'Mapbender\CoreBundle\Element\Type\IconClassType'|
|'target_element'|'Mapbender\CoreBundle\Element\Type\TargetElementType'|
|'extent'|'Mapbender\CoreBundle\Form\Type\ExtentType'|
|'layertree_menu'|'Mapbender\CoreBundle\Element\Type\LayerTreeMenuType'|

## No passing around of form type instances
Form types are conceptually singleton services, meaning for each form type, there should only be one object
at any one time.

Symfony 3 enforces this and no longer supports passing instances into the form builder.

Before:
```
  $builder->add('whatever', new ACLType(), array(
     <...>
  ));
```

After:
```
  $builder->add('whatever', 'FOM\UserBundle\Form\Type\ACLType', array(
     <...>
  ));
```

This means every form type with constructor arguments _must_ be a registered service with a `form.type` tag.

### Finding violations
IDE regex search:
```
->(add\s*\(\s*['"][^'"]*['"]\s*,|createForm\s*\()\s*(new\s+|(['"][^'"\\]*['"]))
```
Shell:
```sh
grep -P -- '->(add\s*\(\s*['\''"][^'\''"]*['\''"]\s*,|createForm\s*\()\s*(new\s+|(['\''"][^'\''"\\]*['\''"]))' \
   `find application/src -type f -name '*Type.php' -or -wholename '*/Controller/*.php'`
```

## Form type option deprecations
### Complete removals
* `read_only`
* `max_length`
* `pattern`

These correspond 1:1 to HTML attributes and should be passed in the `attr` option. Symfony 3 disallows this redundancy and only supports `attr`.

Before:
```
  $builder->add('katze', 'text', array(
    'label' => 'mb.katzenelement.admin.label.katze',
    'max_length' => 17,
    'read_only' => true,
    'pattern' => 'xyz',
  ));
```
After:
```
  $builder->add('katze', 'Symfony\Component\Form\Extension\Core\Type\TextType', array(
    'label' => 'mb.katzenelement.admin.label.katze',
    'attr' => array(
       'maxlength' => 17,
       'readonly' => 'readonly',
       'pattern' => 'xyz',
    ),
  ));
```

### Option renames
* `EntityType` option `property` should be renamed as is to `choice_label`
* `CollectionType` option `type` should be renamed to `entry_type`
* `CollectionType` option `options` should be renamed to `entry_options`

## Inversion of `choices`
The default expectation of passing `value` => `label` mappings into `ChoiceType` is a legacy design mistake, preventing proper modelling of nested choice groups, that was maintained for compatibility only.

`choices` mappings should be inverted to `label` => `value` format, and amended with a `'choices_as_values' => true` for forward compatibility with Symfony 3.

Symfony 3 has not just updated the default for choices_as_values to true but throws an error if you try to set it to false.

Symfony 4 removes the choices_as_values option, but expects the same `label` => `value` mapping structure as Symfony 3.

Before:
```
  $builder->add('farbe', 'Symfony\Component\Form\Extension\Core\Type\ChoiceType', array(
    'label' => 'mb.katzenelement.admin.label.farbe',
    // implizit Default in Symfony 2
    // 'choices_as_values' => false,
    'choices' => array(
          // "submit value" => "visible option label"
          'red' => 'I like red',
          'yellow' => 'I like gelb',
          'green' => 'I like green',
          'blue' => 'I like blue',
    ),
  ));
```
After:
```
  $builder->add('farbe', 'Symfony\Component\Form\Extension\Core\Type\ChoiceType', array(
    'label' => 'mb.katzenelement.admin.label.farbe',
    'choices_as_values' => true,
    'choices' => array(
        // "visible option label" => "submit value"
        'I like red' => 'red',
        'I like yellow' => 'yellow',
        'I like green' => 'green',
        'I like blue' => 'blue',
    ),
  ));
```

## Labels in the form type, not in the template
Each form type has a `label` option. This is where the label for the field should be placed. Values can use translation catalog keys, they will be translated automatically in the form theme.

Labels in a twig template require writing down each field in a twig template, even for trivial forms, which is error prone. They also impede form theme updates.

## No reimagining of form theme markup in a template
The form template _should_ be used to distribute fields into a more complex visual structure, like grids or multiple tabs.

It _should_ _not_ contain inputs, labels and form theme-specific structures, such as `labelInput`, `checkWrapper` et al. The form theme is responsible for generating markup and dealing with legacy constructs and css.

As of Mapbender 3.0.8-beta1, the default form theme's generated markup for checkboxes has been fixed. The theme can now generate appropriate markup for all basic form fields with a simple `{{ form_row(form.some_field) }}`, and can generate markup for entire forms with `{{ form_widget(form) }}`.

