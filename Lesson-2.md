# Render a template

```
>>> from django.template import Template, Context
>>> t = Template('My name is {{ name }}.')
>>> c = Context({'name':'Jeremy'})
>>> print(t.render(c))
My name is Jeremy.
>>> c = Context({'name':'Josh'})
>>> print(t.render(c))
My name is Josh.

```