Templates are HTML files that are used to construct the final HTML that is sent to the client.

### Variables
Variables are provided by the view through the [context](https://github.com/wycre/CS3300-Team-2-9/wiki/GE04-%E2%80%90-1-%E2%80%90-Views#the-context) variable. They are added to the template using `{{` and `}}`.
For example:
```
My first name is {{ first_name }}. My last name is {{ last_name }}.
```

The template renderer will replace all instances of the variable with the content of the variable in the context.

### Tags
Tags provide additional logic to the rendering processes, they are surrounded by `{%` and `%}`.

You can use structures like if statements and for loops in them.

[Click here for the full list of built in tags](https://docs.djangoproject.com/en/5.0/ref/templates/builtins/#ref-templates-builtins-tags)

### Filters
Filters are transformations on variables. They mutate the way the data inside the variable is rendered. They are used by putting a `|` symbol then the name of the filter immediately after the variable name.

For example, some variables may contain strings with newlines in them.

In order to get them to properly render you could use"
`{{ description|linebreaks }}` or `{{ description|linebreaksbr }}`

[Full list of filters](https://docs.djangoproject.com/en/5.0/ref/templates/builtins/#ref-templates-builtins-filters)
